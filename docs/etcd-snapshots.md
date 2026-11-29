---
id: automated-upgrades
author: Davide Macario
date: 2026-09-20
tags:
  - kubernetes
  - upgrades
  - homelab
  - ci/cd
---

# etcd snapshots to RustFS

This document describes the etcd snapshot strategy used as a disaster recovery method in the k8s cluster.

Snapshots are enabled by default on k3s - see [docs](https://docs.k3s.io/cli/etcd-snapshot) - but they are stored on the nodes themselves.
This document explains my configuration, where I use RustFS (S3-compatible storage) running on my NAS as backend.

## 1. Configure S3 for K3s snapshots

K3s supports S3 as backend to store snapshot.
It also supports passing configuration parameters for S3 via a secret in the `kube-system` namespace - see [docs](https://docs.k3s.io/cli/etcd-snapshot#s3-configuration-secret-support).

> [!IMPORTANT]
>
> The secret can't be used to **restore** a snapshot, as it needs the Kube API to be defined...

To enable and configure S3 as backend:

1. Create a bucket in RustFS (e.g. `k3s-etcd-snapshots`) and an access key restricted to it.
   Access key policy (allows read + write on any object):

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "s3:GetBucketLocation",
           "s3:ListBucket",
           "s3:ListBucketMultipartUploads",
           "s3:GetObject",
           "s3:PutObject",
           "s3:DeleteObject",
           "s3:AbortMultipartUpload",
           "s3:ListMultipartUploadParts"
         ],
         "Resource": [
           "arn:aws:s3:::k3s-etcd-snapshots",
           "arn:aws:s3:::k3s-etcd-snapshots/*"
         ]
       }
     ]
   }
   ```

2. Create the Secret and seal it.
   It will be defined as part of the `system-configuration` ArgoCD app.

   ```yaml
   apiVersion: v1
   kind: Secret
   metadata:
     name: k3s-etcd-snapshot-s3-config
     namespace: kube-system
   stringData:
     etcd-s3-endpoint: 192.168.178.254:30292 # RustFS S3 API
     etcd-s3-bucket: k3s-etcd-snapshots
     etcd-s3-folder: cluster-1
     etcd-s3-region: eu-west-1
     etcd-s3-access-key: <access key>
     etcd-s3-secret-key: <secret key>
     etcd-s3-insecure: "true" # accessing it via IP
     etcd-s3-retention: 30 # 3 nodes x 10 snapshots each
   ```

3. To enable S3 for snapshots, it is possible to use a [drop-in config](https://docs.k3s.io/installation/configuration#value-merge-behavior):

   ```yaml
   # /etc/rancher/k3s/config.yaml.d/etcd-snapshot-s3.yaml
   etcd-s3: true
   etcd-s3-config-secret: k3s-etcd-snapshot-s3-config
   etcd-snapshot-schedule-cron: "0 */12 * * *"
   etcd-snapshot-retention: 5 # local copies
   ```

   This is part of the Ansible playbook [`k3s_enable_s3_snapshot.yml`](../playbooks/k3s_enable_s3_snapshot.yml), and the copied config is found [here](../kubernetes/system-configuration/drop-in-config-k3s/etcd-snapshot-s3-patch.yaml).

4. Verify: `sudo k3s etcd-snapshot save --name manual-test` on one server, then `sudo k3s etcd-snapshot ls` should list it with an `s3://` location, and the object should appear in RustFS.

## 2. Pre-upgrade snapshot

Upgrades are performed via the K3s System Upgrade Controller, and new version are rolled out by means of an ArgoCD sync that bumps the "desired" K3s version.
As a way to easily rollback from failed K3s system upgrades, it is possible to ensure that before syncing such update in the `system-upgrade` app, ArgoCD launches a **pre-sync hook** that triggers a snapshot.

> [!NOTE]
>
> Running the snapshot as a `prepare` step is not the right way, as `prepare` steps run after the new Plan is already stored in etcd: restoring that snapshot would bring back the new Plan, and SUC would immediately upgrade the nodes again.
> A pre-sync hook runs before Argo CD applies the new Plan, so the snapshot contains the old one.

This snapshot will be triggered via a K8s `Job` - `kubernetes/system-upgrade/pre-upgrade-snapshot.yaml`, included in the [kustomization](../kubernetes/system-upgrade/kustomization.yaml):

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  generateName: pre-upgrade-etcd-snapshot-
  namespace: system-upgrade
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation,HookSucceeded
spec:
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      hostPID: true
      nodeSelector:
        node-role.kubernetes.io/control-plane: "true"
      tolerations:
        - operator: Exists
      containers:
        - name: snapshot
          image: alpine:3.22
          securityContext:
            privileged: true
          command: ["chroot", "/host"]
          args: ["k3s", "etcd-snapshot", "save", "--name", "pre-upgrade"]
          volumeMounts:
            - name: host
              mountPath: /host
      volumes:
        - name: host
          hostPath:
            path: /
```

The hook runs on every sync of the application, even a no-op one, and in any case the snapshots are covered by the retention policy.
If the Job fails, the sync stops and no upgrade starts (see `hook` and `hook-delete-policy`).

## Restore runbook

These are the steps to restore the whole cluster to the state of an etcd snapshot (see [K3s docs](https://docs.k3s.io/datastore/backup-restore)).

1. Revert the K3s PR on `main` so Argo CD does not re-apply the newer Plan.
2. Stop K3s on **all** servers: `sudo systemctl stop k3s`.
3. On all servers, put back the old binary (the techno_tim roles install it to `/usr/local/bin/k3s`):

   ```bash
   OLD_VERSION=v1.36.4+k3s1
   sudo curl -fLo /usr/local/bin/k3s "https://github.com/k3s-io/k3s/releases/download/${OLD_VERSION//+/%2B}/k3s"
   sudo chmod +x /usr/local/bin/k3s
   ```

4. On the first server (`heiloo`), find the snapshot (`pre-upgrade-<node>-<timestamp>`) in RustFS and reset the cluster from it.
   The S3 settings must be passed as flags because the config Secret is not readable while the cluster is down:

   ```bash
   sudo k3s server --cluster-reset \
     --cluster-reset-restore-path=<snapshot name> \
     --token=<k3s_token from the vault> \
     --etcd-s3 --etcd-s3-endpoint=nas.lan:9000 --etcd-s3-bucket=k3s-etcd-snapshots \
     --etcd-s3-folder=dmhosted --etcd-s3-access-key=<...> --etcd-s3-secret-key=<...> [--etcd-s3-insecure]
   ```

5. Start K3s on the first server: `sudo systemctl start k3s`.
6. On the other servers, remove the old datastore and start K3s so they rejoin:

   ```bash
   sudo rm -rf /var/lib/rancher/k3s/server/db/
   sudo systemctl start k3s
   ```

7. Verify `kubectl get nodes -o wide` (old version everywhere) and that Argo CD shows `system-upgrade` as Synced.

---

## Links

- [k3s etcd-snapshot](https://docs.k3s.io/cli/etcd-snapshot#s3-configuration-secret-support)
