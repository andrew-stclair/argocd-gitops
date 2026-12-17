# argocd-gitops

## Initial bootstrap

### Step 1: Bootstrap Argo CD on Your Fresh k3s Cluster

On the k3s server node, create `/var/lib/rancher/k3s/server/manifests/argocd.yaml` so k3s's built-in Helm controller performs the initial installation:

```bash
sudo tee /var/lib/rancher/k3s/server/manifests/argocd.yaml << 'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: argocd
---
apiVersion: helm.cattle.io/v1
kind: HelmChart
metadata:
  name: argo-cd
  namespace: kube-system
spec:
  repo: https://github.io
  chart: argo-cd
  version: 10.20.12
  targetNamespace: argocd
  valuesContent: |-
    configs:
      params:
        server.insecure: true
    server:
      ingress:
        enabled: true
        ingressClassName: traefik
        hostname: argocd.andrew-stclair.com
EOF
```

Wait for all Argo CD pods to start and become ready:
```bash
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s
```

(Optional) Retrieve the initial `admin` password if you want to log into the web UI:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

### Step 2: Trigger the App-of-Apps Handover

Apply `root-app.yaml` directly from the repository:
```bash
kubectl apply -f https://github.com/andrew-stclair/argocd-gitops/raw/refs/heads/master/bootstrap/root-app.yaml
```

Watch Argo CD discover `apps/argocd.yaml` and adopt the existing Helm release:
```bash
kubectl get applications -n argocd -w
```

Wait until both `root-app` and `argo-cd` show `SYNC STATUS: Synced` and `HEALTH STATUS: Healthy`. Press `Ctrl+C` to exit the watch.

### Step 3: Remove the k3s Bootstrap Manifest

Once Argo CD is managing itself (`Synced` and `Healthy`), remove the k3s bootstrap file so the k3s Helm controller no longer manages the release:
```bash
sudo rm /var/lib/rancher/k3s/server/manifests/argocd.yaml
```

### Step 4: Ongoing Day-2 Workflow

- Upgrading Argo CD: Edit `targetRevision: 10.20.12` in `apps/argocd.yaml`, commit, and push to `master`.
- Changing Argo CD settings: Edit `configs/argocd/values.yaml`, commit, and push to `master`.
- Adding new cluster apps: Create a new `Application` manifest inside `apps/` (and its values file under `configs/<app-name>/`), commit, and push. `root-app` will deploy it automatically.

## authentik

authentik is deployed by `apps/authentik.yaml` and served at https://auth.andrew-stclair.com through Traefik.

The `authentik-secrets` Secret (namespace `authentik`) is generated automatically with random values by a PreSync hook Job (`manifests/authentik/secret-generator.yaml`) on first sync. An existing Secret is never overwritten. Do not delete it: that would lose the database password and the secret key.

Retrieve the values:
```bash
kubectl -n authentik get secret authentik-secrets -o jsonpath="{.data.secret-key}" | base64 -d; echo
kubectl -n authentik get secret authentik-secrets -o jsonpath="{.data.postgres-password}" | base64 -d; echo
```

On first visit, set the `akadmin` password at https://auth.andrew-stclair.com/if/flow/initial-setup/.

### Recovering empty authentik secrets

An earlier secret-generator version could create empty values because its image
did not include `openssl`. If the authentik PreSync hook reports missing or
empty keys, inspect which keys are empty without displaying their values:

```bash
for key in secret-key postgres-password; do
  if value="$(kubectl -n authentik get secret authentik-secrets -o "jsonpath={.data.$key}")"; then
    if [ -n "$value" ]; then echo "$key: present"; else echo "$key: empty or missing"; fi
  else
    echo "Could not read authentik-secrets" >&2
    break
  fi
done
```

Only if PostgreSQL has never initialized and authentik has never been used,
generate a replacement for each empty key (run once per empty key):

```bash
openssl rand -hex 32 | tr -d '\n' | base64 | tr -d '\n'; echo
```

Run `kubectl -n authentik edit secret authentik-secrets` and put each generated
value under its corresponding key in `data`. The first `tr` removes the
newline from the generated value before it is encoded. Leave nonempty values unchanged.
Retry the authentik sync, then restart its server and worker Deployments if they
were already running with empty values. If either PostgreSQL or authentik was
previously initialized, do not rotate its credential this way: restore the
original value instead. Never delete the database PVC to recover a password.
