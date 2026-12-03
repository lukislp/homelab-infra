# Velero: nightly application PVC backups to R2

Postgres already has offsite backups (CNPG barman plugin -> R2, 30d retention, see
`00j-cnpg-barman-cloud-plugin.md`). Everything else
worth keeping lived only on local-path PVs on the Pis: uptime-kuma's manually configured
monitors, grafana's manually configured Telegram contact point, autodoc's changelog/drift
history + admin config, homelab-hub's link data, qdrant's embeddings. A node SSD failure
meant losing them.

## Build vs. buy

A self-built orchestrator (scale down -> tar -> upload -> scale up, guaranteed-restart
trap, per-namespace RBAC) was designed first and deliberately discarded: Velero covers the
same requirements as the industry-standard tool - kopia file-system backups (compressed,
deduplicated), per-schedule TTL retention exactly like CNPG's, pre-backup hooks solving
consistency WITHOUT downtime, Prometheus metrics for alerting, and a real restore CLI.
Choosing and integrating the standard beats re-implementing it. Not chosen: CSI snapshots
(local-path has none - that's why the node-agent/file-system mode), Kasten/Stash
(license-gated), K8up (fine, but Velero's single-credential model fits the shared-token
requirement better).

## Install (by hand, like the other operators - no helm-controller in this cluster)

```bash
helm repo add vmware-tanzu https://vmware-tanzu.github.io/helm-charts
kubectl create namespace velero
kubectl label ns velero pod-security.kubernetes.io/enforce=privileged  # node-agent mounts /var/lib/kubelet/pods
helm upgrade --install velero vmware-tanzu/velero -n velero -f cluster/10-velero-values.yaml
```

## Credentials: ONE R2 token for every offsite backup

Velero reuses the exact token CNPG's barman uses - deliberately: revoking that one token
at Cloudflare kills every offsite backup path at once. It lives in TWO cluster secrets;
rotation is one command block:

```bash
AK=<new access key id>; SK=<new secret access key>
kubectl -n studylife-scale create secret generic r2-backup-credentials \
  --from-literal=ACCESS_KEY_ID="$AK" --from-literal=ACCESS_SECRET_KEY="$SK" \
  --dry-run=client -o yaml | kubectl apply -f -
printf "[default]\naws_access_key_id=%s\naws_secret_access_key=%s\n" "$AK" "$SK" \
  | kubectl -n velero create secret generic velero-r2-credentials \
      --from-file=cloud=/dev/stdin --dry-run=client -o yaml | kubectl apply -f -
kubectl -n velero rollout restart deploy/velero ds/node-agent
kubectl -n studylife-scale annotate cluster studylife-pg cnpg.io/reloadedAt="$(date -Is)" --overwrite
```

## What gets backed up (opt-in only)

Volumes join the nightly 03:00 run (TTL 72h) via pod annotation
`backup.velero.io/backup-volumes: <volume>` in each app's own repo:

| App (namespace) | Volume | Consistency |
|---|---|---|
| uptime-kuma (monitoring) | data | sqlite3 `.backup` pre-hook writes `kuma.db.velero-snapshot` |
| grafana (monitoring) | data | none - image has no sqlite3 CLI; accepted, 7 nightly states as fallback |
| autodoc-server (homelab-autodoc) | data, config | files only appended/rewritten atomically |
| homelab-hub (homelab-hub) | data | small JSON store |
| qdrant (studylife-ai) | storage | crash-consistent; embeddings re-derivable at worst |
| studylife-ai | data | agent checkpoints; crash-consistent, accepted |
| studylife-mcp | data | oauth.db (MCP client registrations/tokens) |
| studylife-developers | data | KeyStore - every registered OAuth client (irreplaceable) |
| studylife-webhooks | data | webhook registrations (target_url/events/secret) |
| github-dashboard | data | sessions + per-user preferences (SQLite, WAL mode) |

A second schedule, `velero-cluster-state` (03:30, resources only, no volumes), preserves
the hand-curated Kubernetes state nothing else holds: the sealed-secrets private keys
(without them every SealedSecret in every repo is undecryptable forever), the
studylife-internal-ca key, the surgically-patched studylife-gateway listener list,
NginxProxy/ProxyClass/MetalLB config, tailscale operator state, flux auth secrets.
Restore of a single object goes through a Restore CR with `includedResources` +
`labelSelector`/resource filters - never blanket-restore kube-system onto a live cluster.
Drill performed 2026-08-24: the two sealed-secrets keys restored via exactly that filtered
path into a scratch namespace came back byte-identical to the live ones (md5-verified).

Deliberately NOT backed up: prometheus TSDB + loki logs (observability data, accepted
loss), Postgres (CNPG barman owns it), redis (cache, rebuilds itself), the autodoc
collector-token PVC - a file-system backup needs a running pod, and the collector pod
lives for about a minute a night; losing the token costs one device-grant approval click -
and piwatch's NVMe history (hostPath: Velero's file-system backup does not support
hostPath volumes at all; trend data, accepted, would need a move to a PVC to change).

Hard-learned rule: an opt-in annotation only works if the pod's NAMESPACE is in the
nightly-pvc schedule's includedNamespaces list - the first rollout of studylife-mcp and
two since-removed apps shipped annotations without the namespaces, and nothing happened,
silently. When a new app opts in, extend the schedule list in the same change.

Coverage was completed 2026-09-13: studylife-alexa (removed 2026-12-03 (old Alexa skill retired; the skill now runs on lukislp/voice-bridge)), studylife-developers,
studylife-webhooks and github-dashboard were the last namespaces holding a PVC but
appearing in neither schedule. Three already carried the opt-in annotation and had been
backing up nothing at all - exactly the failure mode above; studylife-developers got its
annotation in the same round. Every namespace with a PVC is now in one of the two lists.

## Restore

```bash
# NOTE: "get backup" is ambiguous in this cluster - Longhorn ships a Backup CRD too and
# wins the short name. Always spell Velero's out, or kubectl silently queries the wrong API.
kubectl -n velero get backups.velero.io              # pick one
velero restore create --from-backup <name> \
  --include-namespaces monitoring --selector app=uptime-kuma \
  --namespace-mappings monitoring:restore-test     # drill: restore beside prod, not over it
```
For uptime-kuma prefer `kuma.db.velero-snapshot` over `kuma.db` if the raw file is
suspect: stop the pod, replace kuma.db with the snapshot copy, start.
Without the velero CLI, a `Restore` custom resource with the same fields does the same.

Drill performed 2026-08-24 (uptime-kuma -> restore-test namespace): PVC data restored via
the node-agent, pod came up 1/1, raw kuma.db AND the hook snapshot both held all 11
monitors, restore Completed with 0 errors. Two learnings baked in:
- cert-manager-issued TLS secrets carry no app label, so a label-selected backup skips
  them - in a real disaster cert-manager re-issues them from the Certificate object; in a
  namespace-mapping drill, copy the secret over by hand or the pod blocks on FailedMount.
- CRD name clash: bare `kubectl get backup` resolves to CNPG's backups.postgresql.cnpg.io.
  Always use `kubectl -n velero get backups.velero.io`.

Gotcha found during the first verification run: a backup started immediately after a
rollout can attempt its pre-hook against the terminating old pod - the hook counts as
attempted but the snapshot lands nowhere. Nightly timing makes this a non-issue; for
manual runs, wait for the rollout to settle first.

## Monitoring

Prometheus scrapes the velero server (job `velero`, monitoring/01-prometheus.yaml);
`07-grafana-alerting.yaml` fires when the last successful `velero-nightly-pvc` backup is
older than 26h - same staleness pattern as the autodoc collector rule.

A second rule, `alert-velero-deletion-failing`, fires when expired backups cannot be
deleted (`velero_backup_deletion_failure_total` grows). "Backup too old" alone is not
enough: retention is a promise too, and a failing deletion leaves data in R2 far past the
72h TTL without any other signal (see the next section).

## Retention: verify it, do not assume it

The TTL is only the intent. What actually leaves R2 is decided by the deletion run, so
check it after any Velero or kopia change, and whenever a privacy statement quotes the
number.

```bash
# Every backup should be Completed and younger than TTL + 1 day. Anything in "Deleting"
# with an expiration in the past is a retention failure, not a cosmetic state.
kubectl -n velero get backups.velero.io \
  -o custom-columns=NAME:.metadata.name,PHASE:.status.phase,EXP:.status.expiration
# Why a deletion failed (the controller re-creates the request about once an hour):
kubectl -n velero get deletebackuprequests.velero.io \
  -o custom-columns=BACKUP:.spec.backupName,PHASE:.status.phase,ERR:.status.errors
```

Velero deletes in a fixed order: PV snapshots, then the pod volume (kopia) snapshots, then
the backup's own files under `velero/backups/<name>/` in the bucket. If the kopia step reports
an error, the log says `Skipping removal of backup from backup storage due to previous
errors` and **nothing** of that backup is removed from R2. The Backup object then stays in
`Deleting` with no finalizer and no deletionTimestamp; removing finalizers does not help,
and deleting the Backup object by hand does not help either (the backup sync controller
re-creates it from the files still in the bucket).

Incident 2026-10-14 to 2026-11-18 (found 2026-11-18): every expired `velero-nightly-pvc`
backup since 2026-10-11 (and `grafana-pre-13-20260916094004`) stayed in R2. Each deletion
request failed for all 15 pod volume snapshots with `unable to load manifest contents ...
BLOB not found` for kopia manifest blobs (`q...`). Backups of `velero-cluster-state`
(resources only, no kopia data) expired normally. At the same time the hourly
`*-kopia-maintain-job` runs, which open the repositories fresh, all succeed. The velero
server pod had been running since 2026-10-02. Working hypothesis (not proven): the
long-running server holds a stale kopia index/manifest cache after the maintenance jobs
compacted the manifest blobs, so it looks for blobs that no longer exist. Fix procedure:

1. `kubectl -n velero rollout restart deploy/velero` (drops the server's kopia cache; the
   schedules and the BSL are untouched). Wait for `1/1 Running`.
2. Wait for the next garbage-collection pass (about one hour), or trigger it at once with
   `velero backup delete <name> --confirm` for the oldest stuck backup.
3. Re-run the two commands above. Success: the stuck backups disappear and new
   DeleteBackupRequests carry no errors.
4. If the errors persist after the restart, the manifest blobs are really gone from the
   bucket. Then stop and plan a repository reset (new kopia repositories for the affected
   namespaces, then remove the old `velero/kopia/<namespace>/` and
   `velero/backups/<name>/` prefixes in R2), because an R2 lifecycle rule on a kopia
   prefix corrupts the live repository.

CNPG has a related, harmless leftover: the 23 `backups.postgresql.cnpg.io` objects of
September 2026 with `method: barmanObjectStore` were made before the plugin migration. The
plugin only cleans up Backup objects it owns (log line `Deleting backup not in the
catalog`), so these 23 stay as Kubernetes objects although their data is gone from the
bucket (the ObjectStore status `firstRecoverabilityPoint` moves forward every day and
matches the oldest plugin backup). Deleting such a CNPG Backup object never touches the
bucket. The same applies to the Cluster's own `status.firstRecoverabilityPoint` /
`lastSuccessfulBackup` (2026-09): stale in-tree fields; the live values are in
`kubectl -n studylife-scale get objectstores.barmancloud.cnpg.io r2-studylife -o yaml`.
