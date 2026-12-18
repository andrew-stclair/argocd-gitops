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
  repo: https://argoproj.github.io/argo-helm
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

Before a normal authentik sync applies workloads, a PreSync Job waits until the
`longhorn` Application in `argocd` is both Synced and Healthy. The sync remains
waiting if Longhorn is missing or not ready. This does not stop existing
authentik workloads if Longhorn later becomes unhealthy, and selective syncs
do not run hooks.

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

## Longhorn storage

`apps/longhorn.yaml` installs Longhorn 1.12.2, which lists Kubernetes 1.37 as
tested. Longhorn creates the default `longhorn` StorageClass with two replicas
per volume on separate suitable nodes when possible. The default disk path is
`/var/lib/longhorn` on each node. Replication consumes space on multiple nodes
and is not a substitute for an off-cluster backup. The chart's default reclaim
policy is `Delete`: deleting a PVC also deletes its Longhorn volume.

Before pushing these changes to `master`, prepare every node where Longhorn
components or workloads can run. On Debian 13, install iSCSI and the NFS
client (needed for ReadWriteMany volumes and NFS backups):

```bash
sudo apt-get update
sudo apt-get install -y open-iscsi nfs-common
sudo systemctl enable --now iscsid
```

Check that each node has a supported filesystem, mount propagation, sufficient
free disk space and the other [Longhorn prerequisites](https://longhorn.io/docs/1.12.2/deploy/install/).
At least two eligible nodes with enough capacity are needed for two replicas.
Review Longhorn node and disk scheduling before relying on redundancy; the
default disk uses the node's root filesystem unless a separate disk is mounted
there. The Longhorn UI is not authenticated by default and is not exposed by
this configuration.

After pushing, check the Application and the Longhorn components:

```bash
kubectl -n argocd get application longhorn
kubectl -n longhorn-system get pods
kubectl -n longhorn-system get nodes.longhorn.io
kubectl get storageclass
```

Once Longhorn is healthy and its StorageClass exists, clear the default
status of the k3s `local-path` StorageClass, without removing its
provisioner:

```bash
kubectl annotate storageclass local-path storageclass.kubernetes.io/is-default-class=false --overwrite
kubectl get storageclass
```

Confirm that `longhorn` is the only default. If another default exists, review
its owner before removing its default annotation. While multiple defaults
exist, Kubernetes selects the most recently created default for new PVCs with
no StorageClass specified. K3s manages the local-storage addon and can restore
its default annotation when reapplying its packaged manifest, such as after a
k3s upgrade; check the StorageClasses and repeat the annotation command if
needed. Do not disable the local-storage addon: existing local-path PVCs still
depend on it. Changing the default does not migrate existing PVCs, including
authentik's PostgreSQL data; migration requires a separate backup and restore.

To check provisioning and replica placement, create a temporary PVC and pod
using the default StorageClass. First ensure no resources named
`longhorn-smoke-test` already exist in the `default` namespace:

```bash
kubectl create -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: longhorn-smoke-test
  namespace: default
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: longhorn-smoke-test
  namespace: default
spec:
  restartPolicy: Never
  containers:
    - name: test
      image: busybox:1.36
      command: ["sleep", "3600"]
      volumeMounts:
        - name: storage
          mountPath: /data
  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: longhorn-smoke-test
EOF
kubectl -n default wait --for=condition=Ready pod/longhorn-smoke-test --timeout=300s
kubectl -n default get pvc longhorn-smoke-test
kubectl -n default exec longhorn-smoke-test -- sh -c 'echo longhorn-test > /data/test && cat /data/test'
kubectl -n longhorn-system get volumes.longhorn.io
kubectl -n longhorn-system get replicas.longhorn.io -o wide
```

Confirm the PVC uses `longhorn`, its Longhorn volume is healthy, and its two
healthy replicas are on different nodes. Then remove only the test resources:

```bash
kubectl -n default delete pod longhorn-smoke-test
kubectl -n default delete pvc longhorn-smoke-test
```

Removing the Longhorn Application does not automatically delete the release:
it intentionally has no Argo CD resource finalizer to reduce the risk of
accidentally deleting storage. Plan a separate data migration and uninstall
before removing Longhorn resources or CRDs.
