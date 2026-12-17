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

## Authentik and secrets

- `apps/authentik.yaml` deploys the Authentik chart with `configs/authentik/values.yaml` and the PreSync secret generator in `manifests/authentik/`. The generator creates newline-free random values only when `authentik-secrets` does not exist; preserve existing values and the PostgreSQL PVC.
- A recovered PostgreSQL password previously had a trailing newline: Authentik received it literally, but a `psql` test using `$(cat ...)` silently stripped it. Check exact Secret bytes without exposing them when diagnosing credential mismatches. Do not rotate the Authentik secret key or database credentials without a recovery plan.

## Planned abcdesktop deployment

- This is not yet implemented. The requested setup is an Argo CD-managed abcdesktop installation at `desktop.andrew-stclair.com`, with an Authentik application, access for all authenticated Authentik users, randomly generated secrets, and persistent MongoDB storage.
- The cluster is internal to the home network, with DNS managed by UniFi and no external TLS terminator. The user requested cert-manager and a self-signed private CA until public certificates are available, and can install the CA on client devices. Ensure abcdesktop also trusts Authentik's certificate; do not disable TLS verification.
- The upstream `abcdesktop` chart 4.5.2 uses Helm `lookup` and random values for MongoDB credentials. Argo CD renders with `helm template`, so the default chart can generate different credentials on every render. Arrange deterministic, persistent Secret management before deploying; never rotate MongoDB credentials independently of its database.
- The chart's default configuration includes anonymous and test LDAP authentication. Disable these when configuring Authentik. Its `od_config` value is rendered into a ConfigMap, so do not put OIDC client secrets directly in Helm values or that ConfigMap; arrange a Secret-backed configuration instead.
- Authentik blueprints can provision the application and OAuth provider and read secret values via `!Env` or `!File`. Verify the OAuth flow, private CA trust, DNS, secret lifecycle, and desktop login end to end; rendering manifests alone is insufficient. Offline cluster verification was requested because this workspace has no configured Kubernetes context.
- References: [abcdesktop Helm chart](https://github.com/abcdesktopio/helm), [abcdesktop external authentication](https://www.abcdesktop.io/advanced/4.5/authentication/authexternal/), and [Authentik blueprints](https://docs.goauthentik.io/customize/blueprints/).

## Validation

Render the Argo CD chart with the repository's values (update the version here when the chart is upgraded):

```bash
helm template argo-cd argo-cd --repo https://argoproj.github.io/argo-helm \
  --version 10.20.12 --namespace argocd --values configs/argocd/values.yaml > /dev/null
```

For cluster-side verification, the README documents `kubectl wait` for Argo CD pods and `kubectl get applications -n argocd -w` for Application sync and health.
