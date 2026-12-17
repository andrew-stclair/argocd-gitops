# Repository guidance

## Architecture and workflow

- This is a GitOps configuration repository for a k3s cluster. `bootstrap/root-app.yaml` defines the `root-apps` Argo CD Application, which watches `apps/` on `master` and creates the Applications found there.
- `apps/argocd.yaml` makes Argo CD manage its own `argo-cd` Helm release. Its first source references this Git repository as `$values`; its second source pins the official `argo-cd` chart and reads `configs/argocd/values.yaml` through that reference. Keep the Git source, `$values` reference, and values path consistent.
- Argo CD Applications use the `default` project, target the in-cluster API, and enable automated sync with pruning and self-healing. The Argo CD Application also creates its namespace and uses server-side apply. Changes pushed to `master` can therefore affect the running cluster automatically.
- To add an app, add an Application under `apps/` and place its values under `configs/<app-name>/` when applicable. Update the chart `targetRevision` in `apps/argocd.yaml` to upgrade Argo CD; update `configs/argocd/values.yaml` to change its settings.

## Bootstrap

- Follow the initial k3s HelmChart installation and app-of-apps handover in `README.md`. The bootstrap release name, target namespace, chart version, and settings must align with the self-managed Application and values. Remove the k3s bootstrap manifest only after Argo CD has adopted the release and the Applications are synced and healthy.
- The Helm chart repository is `https://argoproj.github.io/argo-helm`; the bootstrap example in `README.md` currently contains an outdated repository URL. The root Application is named `root-apps`.
- The current values expose Argo CD through Traefik ingress and set `server.insecure: true`; account for the existing ingress/TLS setup before changing either setting.

## Validation

Render the Argo CD chart with the repository's values (update the version here when the chart is upgraded):

```bash
helm template argo-cd argo-cd --repo https://argoproj.github.io/argo-helm \
  --version 10.20.12 --namespace argocd --values configs/argocd/values.yaml > /dev/null
```

For cluster-side verification, the README documents `kubectl wait` for Argo CD pods and `kubectl get applications -n argocd -w` for Application sync and health.
