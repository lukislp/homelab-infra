# Preferring the ms01-k3s node for cluster controllers (manual patches)

The amd64 VM `ms01-k3s` (label `homelab/host=ms01`, taint `dedicated=ms01:PreferNoSchedule`)
takes load off the Pi nodes. Monitoring (Prometheus, Grafana, Loki) has a REQUIRED affinity for
it; everything below uses a PREFERRED one instead, so that if ms01 is down the pods fall back to
the Pis:

```yaml
affinity:
  nodeAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
            - {key: homelab/host, operator: In, values: [ms01]}
tolerations:
  - {key: dedicated, operator: Equal, value: ms01, effect: PreferNoSchedule}
```

Where each controller is configured:

| Controller | Where the placement lives | How it is applied |
| --- | --- | --- |
| Flux (source, kustomize, image-reflector, image-automation) | `flux/00-install.yaml` (local modification, like the probe changes) | patch below; do NOT `kubectl apply -f flux/00-install.yaml` (it recreates the stock cluster-admin binding, see `flux/01-reconciler-rbac.yaml`) |
| cert-manager (3 deployments), cnpg-controller-manager, MetalLB controller, sealed-secrets-controller | upstream static manifests, no file in this repo | patch below, **re-apply after every upgrade** (a fresh upstream manifest resets it) |
| barman-cloud plugin | `cluster/12-barman-cloud-plugin.yaml` | patch below or `kubectl apply -f cluster/12-barman-cloud-plugin.yaml` |
| Velero server | `cluster/10-velero-values.yaml` | helm, see `00g-velero-backups.md` |
| Tailscale operator | studylife-mcp repo, `k8s/08-tailscale-operator-values.yaml` | helm |
| kube-state-metrics | `monitoring/03-kube-state-metrics.yaml` (bootstrap-only file) | patch below |
| uptime-kuma, tempo, otel-collector | `monitoring/` | Flux (`infra-deploy`) |

Not touched: `metrics-server`, `coredns` and `local-path-provisioner` are k3s-managed addons
(`objectset.rio.cattle.io` labels) and would be reverted by k3s; the Longhorn components, the
nginx gateways and the CNPG Postgres instances stay where they are.

## Patch (one controller after the other, wait for each rollout)

```bash
PATCH='{"spec":{"template":{"spec":{
  "affinity":{"nodeAffinity":{"preferredDuringSchedulingIgnoredDuringExecution":[
    {"weight":100,"preference":{"matchExpressions":[{"key":"homelab/host","operator":"In","values":["ms01"]}]}}]}},
  "tolerations":[{"key":"dedicated","operator":"Equal","value":"ms01","effect":"PreferNoSchedule"}]}}}}'

for d in cert-manager/cert-manager cert-manager/cert-manager-cainjector cert-manager/cert-manager-webhook \
         cnpg-system/cnpg-controller-manager cnpg-system/barman-cloud \
         metallb-system/controller kube-system/sealed-secrets-controller \
         monitoring/kube-state-metrics \
         flux-system/source-controller flux-system/image-reflector-controller \
         flux-system/image-automation-controller flux-system/kustomize-controller; do
  kubectl -n "${d%/*}" patch deployment "${d#*/}" --type=strategic -p "$PATCH" &&
  kubectl -n "${d%/*}" rollout status deployment "${d#*/}" --timeout=180s || break
done
```

The Flux controllers come last on purpose: `kustomize-controller` reschedules itself (it is
briefly down, reconciliation resumes on its own).

Note: `cnpg-controller-manager` and `barman-cloud` are the Postgres operator and the backup
plugin. The `Recreate` strategy of `barman-cloud` means a short gap in WAL archiving; run the
patch outside the nightly backup window (03:00).

## Verification

```bash
kubectl get pods -A -o wide --field-selector spec.nodeName=ms01-k3s
```
