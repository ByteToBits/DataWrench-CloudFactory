# Argo CD applications

Each YAML file in this folder is an Argo CD `Application`. The `root` application
(`../bootstrap/root-app.yaml`) watches this folder on `main`, so:

- **Add a component:** commit a new `Application` file here and merge to `main`.
- **Change a component:** edit its file (chart version, values) and merge.
- **Remove a component:** delete its file and merge.

Argo CD picks up changes within about three minutes, or immediately with **Refresh** in its UI.
Only `.yaml`, `.yml` and `.json` files are read; this README is ignored.
