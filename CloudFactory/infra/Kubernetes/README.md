# Kubernetes (GitOps)

Everything running in the `cf-mes` cluster is declared here and applied by Argo CD.
Git is the source of truth: change the files, merge to `main`, and Argo CD makes the cluster match.

| Folder | Contents |
|---|---|
| `bootstrap/` | The `root` Application, applied once by Ansible (`playbooks/k8s_argocd.yml`) |
| `apps/` | One Argo CD `Application` per component, watched by `root` |

Two components are installed by Ansible instead, because they must exist before Argo CD can run:

| Component | Installed by |
|---|---|
| Cilium (pod networking) | `CloudFactory/infra/Ansible/playbooks/k8s_cilium.yml` |
| Argo CD | `CloudFactory/infra/Ansible/playbooks/k8s_argocd.yml` |

Changes on a branch do nothing until merged: the `root` application follows `main` only.
