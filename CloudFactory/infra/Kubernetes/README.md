# Kubernetes (GitOps)

Everything running in the `cf-mes` cluster is declared here and applied by Argo CD.
Git is the source of truth: change the files, merge to `main`, and Argo CD makes the cluster match.

| Folder | Contents |
|---|---|
| `bootstrap/` | The `root` Application, applied once by Ansible (`playbooks/k8s_argocd.yml`) |
| `apps/` | One Argo CD `Application` per component, watched by `root` |
| `manifests/` | Plain Kubernetes YAML that an `Application` points at (pools, issuers, routes) |

Two components are installed by Ansible instead, because they must exist before Argo CD can run:

| Component | Installed by |
|---|---|
| Cilium (pod networking) | `CloudFactory/infra/Ansible/playbooks/k8s_cilium.yml` |
| Argo CD | `CloudFactory/infra/Ansible/playbooks/k8s_argocd.yml` |

Changes on a branch do nothing until merged: the `root` application follows `main` only.

## Components

| Application | What it runs | Source | Namespace |
|---|---|---|---|
| `metallb` | MetalLB 0.16.2, layer 2 only (BGP backend off) | Helm `metallb.github.io/metallb` | `metallb-system` |
| `metallb-config` | Pool `mes-gateway` = `10.8.101.100/32`, announced from workers only | `manifests/metallb` | `metallb-system` |
| `cert-manager` | cert-manager v1.21.3 with CRDs (kept if the chart is removed) | Helm `charts.jetstack.io` | `cert-manager` |
| `cert-manager-config` | Internal CA: `ClusterIssuer/cf-internal-ca` (10-year ECDSA CA) | `manifests/cert-manager` | `cert-manager` |
| `envoy-gateway` | Envoy Gateway v1.10.0 with Gateway API v1.6.1 CRDs (tested on Kubernetes 1.34–1.37) | OCI `docker.io/envoyproxy/gateway-helm` | `envoy-gateway-system` |
| `envoy-gateway-config` | Gateway `cf-gateway` on `10.8.101.100:443`, certificates and routes | `manifests/envoy-gateway` | `envoy-gateway-system`, plus routes in each app's namespace |

The `*-config` applications fail and retry for a few minutes on first install, until the chart they depend on has created its CRDs and webhook. That is expected.

Deleting an `Application` file removes that component **and everything it created** (each carries the `resources-finalizer`).

### Using the application VIP

The `mes-gateway` pool has `autoAssign: false`: a `LoadBalancer` service gets `10.8.101.100` only by asking for it.

```yaml
metadata:
  annotations:
    metallb.io/loadBalancerIPs: 10.8.101.100
```

Test it, then clean up:

```bash
kubectl create deployment web-test --image=nginx:stable-alpine
kubectl expose deployment web-test --type=LoadBalancer --port=80
kubectl annotate service web-test metallb.io/loadBalancerIPs=10.8.101.100
kubectl get service web-test          # EXTERNAL-IP 10.8.101.100
uv run ansible cf-mes-cp-01 -m shell -a "curl -s -o /dev/null -w '%{http_code}' http://10.8.101.100"   # 200, from Ansible/
kubectl delete service,deployment web-test
```

### Internal certificate authority

`cf-internal-ca` signs certificates for `*.cloud-factory` names. Browsers trust them once the CA is imported on the client:

```bash
kubectl -n cert-manager get secret cf-internal-ca -o jsonpath='{.data.ca\.crt}' | base64 -d > cf-internal-ca.crt
```

On Windows: double-click the file → **Install Certificate** → **Current User** → **Place all certificates in the following store** → **Trusted Root Certification Authorities**.

The CA key exists only inside the cluster. Rebuilding the cluster creates a new CA, which every client must trust again.

### Gateway: reaching apps by name

Every web UI and API in the cluster is reached through one address, `10.8.101.100`, on HTTPS only. Envoy picks the destination from the hostname the browser asks for:

| URL | Service | Listener | Certificate |
|---|---|---|---|
| `https://hubble-ui.cloud-factory` | `kube-system/hubble-ui:80` | `https-hubble-ui` | `hubble-ui-tls` |
| `https://argo-cd.cloud-factory` | `argocd/argocd-server:80` | `https-argo-cd` | `argo-cd-tls` |

Outside the cluster, each name needs:

- a FortiGate DNS record (zone `Cloud-Factory`) pointing to `10.8.101.100`
- the FortiGate policy *Developer VLAN to Kubernetes VIP* (HTTPS to address `CF-MES-VIP`, no SSL inspection)
- the internal CA trusted on the client (see above)

To publish another app: add a listener (hostname, its own `Certificate`, `allowedRoutes` limited to the app's namespace) to `manifests/envoy-gateway/gateway.yaml`, a `Certificate` to `certificates.yaml` and an `HTTPRoute` in the app's namespace to `routes.yaml`. There is no wildcard certificate: browsers reject `*.cloud-factory` because `cloud-factory` is a single-label domain.

Check the gateway from the control node:

```bash
kubectl -n envoy-gateway-system get gateway cf-gateway          # PROGRAMMED True, ADDRESS 10.8.101.100
kubectl -n envoy-gateway-system get certificate                  # READY True
kubectl get httproute -A                                          # both routes listed
```

From Windows PowerShell: `Test-NetConnection 10.8.101.100 -Port 443` should report `TcpTestSucceeded : True`.
