# Edition 4 lab · Cluster changes in Grafana

> 🇪🇸 Versión original en español: [README.md](README.md)
>
> English version of the lab for edition 4 of **Kubernetes sin drama**
> ("Kubernetes without drama"), a newsletter by Leafar Maina (CLM Cloud
> Solutions). File names, the dashboard and its panels keep their Spanish names,
> because that is what you will see in the JSON files and the screenshots; the
> English meaning is given the first time each one appears.

Built and tested on 15 October 2026 on the kind cluster `kind-kubebolt-dev`,
which already had Argo CD. The whole stack is self-hosted OSS installed with
Helm; Grafana Cloud is not used.

Result: a single Grafana dashboard, «Qué cambió en la última hora» ("What
changed in the last hour"), shows at the same time:

1. the **annotation** for each Argo CD sync (piece 1);
2. the **Kubernetes events**, stored in Loki by Grafana Alloy (piece 2);
3. the **ReplicaSets created in the last hour** (piece 3).

Screenshots: `captura-dashboard-oscuro.png` (dark theme, minute 1.6 after the
rollout) and `captura-dashboard-claro.png` (light theme, minute 26).

## What's in this folder

| File | What it is |
|---|---|
| `values-kube-prometheus-stack.yaml` | Prometheus + Grafana. The admin password comes from a Secret |
| `values-loki.yaml` | Loki SingleBinary, filesystem storage, no multi-tenancy, 72 h retention |
| `values-alloy.yaml` | Alloy as a 1-replica Deployment with `loki.source.kubernetes_events` |
| `argocd-notifications-cm.patch.yaml` | `service.grafana` + `context.argocdUrl`, to be merged in (no token) |
| `dashboard-que-cambio.json` | The dashboard (uid `que-cambio-1h`) |
| `captura-dashboard-*.png` | Headless screenshots (Chrome + Playwright) |
| `dashboard-graficos-articulo.json` | A separate dashboard with the charts for the article (uid `ed04-graficos`) |
| `grafico-0*.png` | Charts and screenshots for the article (see "Charts for the article") |

## Exact versions

| Component | Version |
|---|---|
| Kubernetes (kind) | v1.35.0 (kind v0.31.0, Cilium 1.19.1 as CNI) |
| Argo CD | v3.4.5 (`quay.io/argoproj/argocd:v3.4.5`) |
| Argo CD notifications catalog | `notifications_catalog/install.yaml` from tag v3.4.5 |
| Chart `prometheus-community/kube-prometheus-stack` | **92.8.0** (prometheus-operator v0.94.1) |
| ↳ Prometheus | v3.15.0 (`quay.io/prometheus/prometheus:v3.15.0-distroless`) |
| ↳ kube-state-metrics | v2.20.0 |
| ↳ node-exporter | v1.12.1 |
| ↳ Grafana chart (subchart) | 13.7.0 |
| ↳ **Grafana image** | **`docker.io/grafana/grafana:13.2.4-distroless`** |
| Chart `grafana/loki` | **7.3.0** (appVersion 3.6.12; actual image `grafana/loki:3.6.11`, see issues) |
| Chart `grafana/alloy` | **1.13.1** (`grafana/alloy:v1.20.1`) |
| Client | Helm v3.18.6, kubectl v1.37.1 |

## Reproducing it from scratch

Requirements: a kind cluster with Argo CD installed and a demo `Application`
whose Git repo you can modify. In this lab: `sm-store-backend`
(`github.com/clm-cloud-solutions/sm-store-backend`, path `manifests`, auto-sync).

Before every `kubectl`/`helm` command, check the context:

```bash
kubectl config use-context kind-kubebolt-dev
[[ "$(kubectl config current-context)" == kind-* ]] || echo "Not a kind cluster!"
```

### 1 · Helm repos

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

### 2 · Prometheus and Grafana

```bash
kubectl create namespace monitoring
# Random password straight into the Secret: it never goes through a file
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin \
  --from-literal=admin-password="$(openssl rand -base64 24 | tr -d '/+=')"

helm upgrade --install kube-prom prometheus-community/kube-prometheus-stack \
  --version 92.8.0 -n monitoring -f values-kube-prometheus-stack.yaml --wait

# Check that the metric for piece 3 exists
kubectl -n monitoring port-forward svc/kube-prom-kube-prometheus-prometheus 9090 &
curl -s 'localhost:9090/api/v1/query?query=count(kube_replicaset_created)'
```

> **If you already have kube-prometheus-stack installed** with a different
> version (here there was an 84.5.0 without Grafana), Helm does not upgrade the
> CRDs. Apply them from the chart itself before the upgrade:
>
> ```bash
> helm pull prometheus-community/kube-prometheus-stack --version 92.8.0 --untar
> kubectl apply --server-side --force-conflicts \
>   -f kube-prometheus-stack/charts/crds/crds/
> ```

### 3 · Loki

```bash
helm upgrade --install loki grafana/loki --version 7.3.0 \
  -n loki --create-namespace -f values-loki.yaml --wait
```

Internal push URL (gateway):
`http://loki-gateway.loki.svc.cluster.local/loki/api/v1/push`.
The Grafana datasource points to `http://loki-gateway.loki.svc.cluster.local`
(uid `loki`).

### 4 · Alloy with Kubernetes events

```bash
helm upgrade --install alloy grafana/alloy --version 1.13.1 \
  -n monitoring -f values-alloy.yaml --wait

# RBAC: the chart's ClusterRole already covers events
kubectl auth can-i watch events -A --as=system:serviceaccount:monitoring:alloy
```

Actual stream labels (for your queries):
`job="loki.source.kubernetes_events"`, `namespace`, `instance`, `service_name`.
The event type is **not** a label: it lives inside the logfmt line
(`type=Warning`, `reason=...`, `kind=...`, `name=...`, `msg="..."`).

### 5 · Dashboard

It is provisioned through a ConfigMap picked up by the Grafana sidecar, so it
survives restarts and needs no credentials:

```bash
kubectl -n monitoring create configmap dashboard-que-cambio \
  --from-file=dashboard-que-cambio.json --dry-run=client -o yaml \
| kubectl label --local -f - grafana_dashboard=1 -o yaml \
| kubectl apply -f -
```

### 6 · Grafana token for Argo CD

Service account `argocd-annotations` with the Editor role, and its token
written straight into `argocd-notifications-secret`. Neither the token nor the
password is ever printed or written to disk:

```bash
kubectl -n monitoring port-forward svc/kube-prom-grafana 13000:80 &
PASS=$(kubectl -n monitoring get secret grafana-admin -o jsonpath='{.data.admin-password}' | base64 -d)
g() { curl -sf -K <(printf 'user = "admin:%s"\n' "$PASS") -H 'Content-Type: application/json' "$@"; }

SA_ID=$(g -X POST localhost:13000/api/serviceaccounts \
  -d '{"name":"argocd-annotations","role":"Editor"}' | jq -r .id)

g -X POST "localhost:13000/api/serviceaccounts/$SA_ID/tokens" -d '{"name":"argocd-notifications"}' \
  | jq -r .key \
  | jq -Rc '{stringData:{"grafana-api-key":.}}' \
  | kubectl -n argocd patch secret argocd-notifications-secret --type merge --patch-file /dev/stdin
unset PASS
```

### 7 · Argo CD notifications → Grafana

Both operations **merge** into whatever the ConfigMap already had; they never
replace it:

```bash
# Official catalog (triggers and templates), only its .data
curl -sL https://raw.githubusercontent.com/argoproj/argo-cd/v3.4.5/notifications_catalog/install.yaml \
| yq -o json '{"data": .data}' \
| kubectl -n argocd patch configmap argocd-notifications-cm --type merge --patch-file /dev/stdin

# service.grafana + context.argocdUrl
kubectl -n argocd patch configmap argocd-notifications-cm \
  --type merge --patch-file argocd-notifications-cm.patch.yaml

# Subscribe ONE app
kubectl -n argocd annotate application sm-store-backend \
  'notifications.argoproj.io/subscribe.on-sync-succeeded.grafana=argocd|sm-store-backend'
```

Check (in Grafana): `GET /api/annotations?tags=argocd`.

### 8 · The change for the screenshot

In the app's repo, a small commit that triggers a rollout. Here
`DEPENDENCY_TIMEOUT_MS: "1000"` was added to the Deployment (the app reads it;
the default is 5000 ms):

```bash
git commit -am "chore: lower DEPENDENCY_TIMEOUT_MS to 1000 ms" && git push
kubectl -n argocd annotate application sm-store-backend argocd.argoproj.io/refresh=normal --overwrite
```

Measured result: push → Argo CD sync at 16:25:07Z → annotation `id 2` in
Grafana at 16:25:07Z → `ScalingReplicaSet`, `SuccessfulCreate`, `Scheduled`,
`Pulled`, `Started` and `Killing` events in Loki → ReplicaSet
`store-backend-6cd96cd665` in the table at 0.5 min.

## The dashboard

Default range: last hour. Refresh: 30 s. Variables: `namespace` (from Loki,
default `sm-store`) and `tipo` (event type: Warning, Normal; both by default).

1. **Time series** «store-backend · CPU por pod» (CPU per pod). The app does not
   expose HTTP metrics, so CPU is used instead. It carries an annotation layer,
   «Syncs de Argo CD», filtered by the `argocd` tag and limited to this panel.
   ```promql
   sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="sm-store", pod=~"store-backend-.*", container="app"}[2m]))
   ```
2. **Logs** «Eventos de Kubernetes (Loki)» (Kubernetes events). Warnings show up
   in yellow and Normal events as info:
   ```logql
   {job="loki.source.kubernetes_events", namespace=~"$namespace"}
     | logfmt | type=~"$tipo"
     | drop detected_level
     | label_format level=`{{ if eq .type "Warning" }}warning{{ else }}info{{ end }}`
     | line_format `{{ .type }}  {{ .kind }}/{{ .name }}  {{ .reason }}: {{ .msg }}`
   ```
3. **Table** «ReplicaSets creados en la última hora» (ReplicaSets created in the
   last hour), with the owning Deployment and the age in minutes (orange if it
   is under 15 min):
   ```promql
   max by (namespace, owner_kind, owner_name, replicaset) (
     round((time() - kube_replicaset_created{namespace=~"$namespace"}) / 60, 0.1)
     * on (namespace, replicaset) group_left (owner_kind, owner_name)
     kube_replicaset_owner
   ) < 60
   ```

## Charts for the article

Taken with real data from the lab, from a separate dashboard
(`dashboard-graficos-articulo.json`, uid `ed04-graficos`, loaded through the
Grafana API), with a headless browser at 2x. The times shown are Madrid time
(CEST): 18:25 in the images is 16:25Z in this README.

| File | What it shows | Range |
|---|---|---|
| `grafico-01-anotacion-tooltip.png` | The Argo CD annotation with its tooltip ("Application sm-store-backend has been successfully synced…", tags `argocd` and `sm-store-backend`) over the rollout events | 16:24:30–16:26Z |
| `grafico-02-rollout-eventos.png` | The same rollout, without the tooltip: 18 events in 25 s, stacked by reason. Blues: the new pod starts; green and orange: ReplicaSet and Deployment; reds: the old pod goes away. You can see the three waves (pod 1, pod 2, cleanup) | 16:24:30–16:26Z |
| `grafico-03-api-server-vs-loki.png` | Stored events: the API server (`apiserver_storage_objects{resource="events"}`) stays between 240 and 780 because it deletes them after an hour; Loki (`count_over_time(...[72h])`) only grows, from ~2,400 to ~4,000 | 18:00–20:45Z |
| `grafico-04-eventos-por-namespace.png` | Events per 10 min by namespace. The app (`sm-store`, in red) is a thin strip under the annotation; the volume comes from Trivy (scans), `monitoring` and `kube-system` | 16:00–20:45Z |
| `grafico-05-warnings-por-motivo.png` | Warnings over those almost 5 hours: PolicyViolation 758 (Kyverno), Unhealthy 203 (196 of them are Grafana probes during issue 7), BackoffLimitExceeded 33 (Trivy Jobs) | 16:00–20:45Z |
| `grafico-06-pieza2-api-server-vs-loki.png` | Piece 2 in one image: at the top, `kubectl get events -n sm-store` comes back empty at 22:51 CEST while the rollout's pods are still running (4 h 26 min); at the bottom, Grafana Explore returns the 18 rollout events from Loki | — |

Notes:

- **None of the charts shows latency.** The demo app does not expose HTTP
  metrics (issue 23), so the annotation sits over per-pod CPU in
  `captura-dashboard-*.png` and over the rollout events in
  `grafico-01`/`02`. With an app that exposes latency, the same annotation
  layer (tag `argocd`) works exactly the same on that panel.
- In `grafico-01`, Grafana anchors the annotation tooltip at the bottom, on the
  marker. To keep it from covering the bars, that screenshot comes from panel 5,
  a twin of panel 4 with the Y axis starting at −2 (the negative labels are
  hidden with a value mapping) and `decimals: 0`. The data is the same.
- The API server series starts at 18:00Z because Prometheus keeps nothing
  earlier (issue 27). That is why the tooltip sits on a Loki events panel and
  not on CPU: the CPU data from 16:25Z is no longer in Prometheus.
- The Warnings panel uses a range query in 10-minute buckets and a bar gauge
  that sums them, with a fixed `max: 800`. With an instant query, Grafana 13.2.4
  drew a single bar; without `max`, each bar was scaled against its own highest
  bucket.
- Each chart opens with `/d-solo/ed04-graficos/x?panelId=N&from=…&to=…`.

## Issues found

Everything that did not work the first time, in the order it came up.

### Before starting: the cluster

1. **Argo CD was not syncing: `lookup argocd-redis: i/o timeout`.** All three
   apps were in `Unknown`. The root cause was the Mac's disk at 97%: Docker
   restarted and the kind containers **changed IPs** (the worker went from
   172.18.0.4 to 172.18.0.2, and .4 was taken by another kind cluster). Cilium
   was left with 50 of 57 `CiliumEndpoints` pointing to stale IPs and was
   applying identities and NetworkPolicies to the wrong pods. The agent said so:
   `cannot take ownership of CEP that is not local: pod's hostIP "172.18.0.4",
   cilium nodeIP "172.18.0.2"`. **Fix:** free up disk space and restart Cilium
   and all pods. Lesson: with several kind clusters running, a Docker restart
   can shuffle the node IPs.

### Prometheus and Grafana

2. **There was already a kube-prometheus-stack (84.5.0, without Grafana).** It
   was reused and upgraded to 92.8.0: a jump of eight major versions. Helm does
   not upgrade CRDs, so they were applied beforehand with
   `--server-side --force-conflicts` from the chart's `charts/crds/crds/`. The
   original release's `prometheus-node-exporter.nameOverride` had to be kept,
   because changing it changes the DaemonSet selector (immutable) and the
   upgrade fails.
3. **The chart's NOTES are wrong when you use `existingSecret`.** They say the
   password is in the Secret `kube-prom-grafana`, which does not exist. It is in
   the Secret you pass in (`grafana-admin`).
4. **Phantom Alertmanager datasource.** With `alertmanager.enabled: false`, the
   chart still provisions an "Alertmanager" datasource pointing to a service
   that does not exist. Fix: `grafana.sidecar.datasources.alertmanager.enabled: false`
   plus `grafana.deleteDatasources`.
5. **Grafana without persistence loses the service account and its token** on
   every restart (SQLite on an emptyDir). `grafana.persistence` (1 Gi) was
   enabled.
6. **Prometheus loses its history on upgrade** because it has no volume. The
   CPU panel starts at 17:55. That was accepted on kind; in a real environment,
   use `prometheus.prometheusSpec.storageSpec`.
7. **Grafana 13.2.4 runs out of CPU while browsing. Cause: the Go GC with 512Mi
   of memory (solved).** Going through the home page, the dashboard list or
   search pins Grafana's CPU (~12 cores with no limit; 1.00 with
   `limits.cpu: 1`) for 3–6 minutes. No dashboard loads, in a normal browser or
   a headless one: the static JS takes 80 s, every 30 s refresh leaves two
   `/api/annotations` requests hanging, and the readiness and liveness probes
   fail (the kubelet even restarted the container).

   **Cause.** The chart sets `GOMEMLIMIT` to 90% of the memory limit: with
   `limits.memory: 512Mi` that comes to 460MiB. Browsing pushes the Go heap from
   ~115 MiB at rest to 300–470 MiB. As it gets close to that limit, the GC runs
   non-stop and eats the CPU. How it was confirmed:
   - at every spike, the working set was stuck at 450–463Mi;
   - the same path (home → `/dashboards` → search → dashboard) was repeated with
     a headless browser. With 512Mi: a spike, pprof unresponsive even with
     4 cores, and a restart triggered by the liveness probe. With 1Gi
     (`GOMEMLIMIT=921MiB`): each screen loads in 1–2 s and CPU stays under
     0.12 cores, with both 4 cores and 1. The heap reached 472 MiB, more than
     the previous limit;
   - with no browser there are no spikes (3 flat hours at 0.01–0.03 cores).

   Red herrings along the way: the `/dto` endpoint and `/api/annotations` (at
   rest they respond in 13–90 ms), Grafana Live (`live.max_connections: 0`
   changes nothing) and the bleve search in the goroutine dump
   (`permissionScopedQuery`). Search does allocate memory, but it is not a loop.

   **Fix:** `limits.memory: 1Gi` and `requests.memory: 256Mi`. The
   `limits.cpu: 1` stays, so a spike cannot eat the host. If the live heap grows
   with more dashboards or users, watch `go_memstats_heap_inuse_bytes` against
   `go_gc_gomemlimit_bytes`.

### Loki

8. **Chart 7.3.0 says Loki 3.6.12, but it deploys the image `grafana/loki:3.6.11`.**
   This README records the actual image.
9. **The memcached caches (`chunksCache`, `resultsCache`) request several GB by
   default.** They were disabled for kind.
10. On startup, Loki warns `Failed to resolve loki-memberlist...: no such host`.
    This is normal in SingleBinary mode while the pod is not Ready; it goes away
    on its own.
11. **The Loki image is distroless** (no `sh`, no `du`): its size is measured
    from the kind node (`docker exec <node> du -sh /var/local-path-provisioner/<pv>`).

### Alloy

12. **RBAC was already fine.** The chart's default ClusterRole includes
    `get/list/watch` on `events`; there were no permission errors.
13. **`type` is not a label.** The actual labels are `job`, `namespace`,
    `instance` and `service_name` (the last one is added by Loki). To filter by
    Warning/Normal you need `| logfmt | type=~"..."`.
14. **`detected_level=unknown` hides the level.** Loki 3.x adds `detected_level`
    as structured metadata and, since the line has no `level=`, its value is
    `unknown`. Grafana prefers it over a computed `level`, so everything showed
    up as `UNK`. Fix: `| drop detected_level` before the
    `label_format level=...`.
15. **Events for cluster-scoped objects arrive without a `namespace` label**
    (for example `PolicyViolation` from Kyverno ClusterPolicies). With
    `All = .+` they were left out; the variable uses `allValue: ".*"`.
16. Event timestamps have one-second precision: many events from the same
    rollout share a timestamp.

### Argo CD annotations

17. **"API key" in the Argo CD docs, service account token in Grafana.** Grafana
    no longer has API keys (since 11.6). The field is still called `apiKey` in
    `service.grafana`, but what goes there is a service account token
    (`glsa_...`) with the Editor role.
18. **`argocd-notifications-cm` was empty**: no triggers, no templates. The
    official catalog from the same tag as Argo CD (v3.4.5) was merged in.
19. **`<no value>` in the annotation text.** The catalog templates use
    `{{.context.argocdUrl}}` and it was not defined. Fix: `context:
    argocdUrl: https://localhost:8080` in the ConfigMap (included in the patch).
20. **As soon as you subscribe the app, an annotation appears**, for the *last*
    sync that happened (one from July). Grafana stamps it with the time of the
    notification, not the time of the sync. It is the first orange line in the
    screenshots (18:20).
21. **Forcing a sync does not create an annotation.** The catalog's
    `on-sync-succeeded` trigger has
    `oncePer: app.status.operationState.syncResult.revision`. A forced sync on
    the same commit logs `already sent` and does not notify. To see the
    annotation you need a **new commit**: step 8 is the real test, not
    `argocd app sync`.
22. Annotations are created at the organization level (`dashboardUID: ""`): the
    dashboard finds them by tag, not by dashboard.

### Dashboard

23. **The demo app does not expose HTTP metrics**, and its container is called
    `app`, not `store-backend`. The panel uses its pods' CPU.
24. **`kube_replicaset_created` carries kube-state-metrics' own labels**
    (`pod`, `container`, `instance`), which make the table confusing. Fix:
    `max by (...)` and a join with `kube_replicaset_owner` to add the owning
    Deployment.
25. ReplicaSets from earlier restarts (here, the cluster-wide `rollout restart`
    at 17:46) fill the table until they are 60 minutes old.

### Process notes (Claude Code)

26. The lab was built with Claude Code. Its permission classifier **blocked two
    actions**: writing the token into `argocd-notifications-secret` and pushing
    to the app's public repo. The operator ran them by hand with a prepared
    script (the commands are the ones in steps 6 and 8).

### After the lab

27. **Prometheus lost everything before 18:00Z.** The cluster's Prometheus
    resource has `retentionSize: 512MB`, and size-based retention deleted blocks
    twice (`prometheus_tsdb_size_retentions_total = 2`): with about 75 pods,
    512 MB covers ~3 hours. It does not come from these values or from the chart
    (both leave it empty): it came from the cluster's original installation, and
    Helm did not remove it on upgrade. It was left as is because it protects the
    Mac's disk. The dashboard screenshots were taken earlier and are not
    affected. If you reproduce the lab, check
    `kubectl get prometheus -A -o jsonpath='{..retentionSize}'` and raise it, or
    set `storageSpec`, if you want more history.
28. **A `line_format` without the message makes Loki swallow events.** With
    `| line_format "{{.kind}}/{{.name}} {{.reason}}"`, the Deployment's two
    `ScalingReplicaSet` events at 16:25:19 ("Scaled up … from 1 to 2" and
    "Scaled down … from 2 to 1") become the same line with the same timestamp,
    and Loki returns them as one: 17 events instead of 18. Without
    `line_format`, with the dashboard's one (which includes `{{.msg}}`), or with
    `count_over_time`, you get 18. To count, use `count_over_time`; to read,
    keep the message in the line.

## How much space Loki takes

Kubernetes events only, from a kind cluster with about 75 pods and quite a lot
of noise (Kyverno, Trivy, Falco, Cilium):

| Point in time | Lines received | Bytes received (uncompressed) | On disk (PVC) |
|---|---|---|---|
| +56 min | 2,153 | 807 KB | 768 KB (WAL 540 KB, chunks 88 KB) |
| +1 h 35 min | 2,307 | 875 KB | 428 KB (chunks 176 KB, WAL 112 KB, TSDB index 52 KB) |
| +4 h | 3,440 | 1,334 KB | 524 KB (26 chunks flushed; no Loki or Alloy restarts) |

Disk usage **goes down** between the first and second measurements. Once data
is flushed to compressed chunks, the WAL is truncated: it drops from 540 KB to
112 KB.

The first batch of lines is not representative. On startup, Alloy picks up
every event the API server still holds (up to 1 h back), and in this case that
coincided with a restart of every pod in the cluster. Between the first and
second measurements, 154 lines came in over 35 minutes (about 4–5 per minute),
with the cluster quiet.

Between +1 h 35 min and +4 h, 1,133 lines came in over 145 minutes: **7.8 per
minute**, at about 405 bytes per line. Almost half of them (506) come from
`trivy-system`: between 18:05 and 19:54Z, Trivy launched 49
`scan-vulnerabilityreport-*` Jobs (5 ended in `BackoffLimitExceeded`), and each
one leaves 5–6 events (Scheduled, Pulled, Created, Started, Completed). The rest
is background noise: `default` 227, no namespace 189, `kube-system` 153 and
`monitoring` 50.

Estimate based on the two measured rates, 4.4 lines per minute (quiet) and 7.8
(with Trivy scans):

| | Per day | 72 h retention |
|---|---|---|
| Lines | 6,300–11,200 | 19,000–34,000 |
| Bytes received (uncompressed) | 2.6–4.6 MB | 7.7–13.7 MB |
| On disk (≈ 0.39 × received, the ratio at +4 h) | 1–1.8 MB | 3–5.3 MB |

This is an extrapolation from 4 hours on a cluster with no incidents; a
CrashLoopBackOff or a batch of deployments will push it up. Even so, the 5Gi PVC
has about a thousand times more space than needed: storing only events in Loki
on filesystem storage fits in any small cluster.

## If you use Grafana Cloud (NOT VERIFIED)

Not tested in this lab: these are the two differences you would expect based
on the documentation.

1. **Argo CD's `apiUrl`** points to your Grafana Cloud stack, with a service
   account token from that stack:
   ```yaml
   service.grafana: |
     apiUrl: https://<your-stack>.grafana.net/api
     apiKey: $grafana-api-key
   ```
2. **Alloy's `loki.write`** uses your stack's Loki endpoint, with the numeric
   Loki user and an Access Policy token with the `logs:write` scope, read from
   an environment variable (never written into the config):
   ```alloy
   loki.write "cloud" {
     endpoint {
       url = "https://logs-prod-<region>.grafana.net/loki/api/v1/push"
       basic_auth {
         username = "<numeric Loki user ID>"
         password = sys.env("GRAFANA_CLOUD_LOGS_TOKEN")
       }
     }
   }
   ```

## Final check

- [x] An Argo CD sync shows up as an annotation on the metrics panel
      (annotation `id 2`, 16:25:07Z, on the CPU panel).
- [x] A rollout's events are still visible in Loki more than an hour later. At
      17:31Z (66 min after the rollout), the API server no longer had **any**
      events in `sm-store` (`kubectl get events` → `No resources found`, because
      of the 1 h `--event-ttl`). Loki was still returning the rollout's
      **18 events**, all between 16:25:07 and 16:25:32Z (`Scheduled`,
      `ScalingReplicaSet`, `SuccessfulCreate`, `Pulled`, `Created`, `Started`,
      `Killing`, `SuccessfulDelete`). The query used for this check counted 17
      because of issue 28; the correct figure is 18.
- [x] The table shows the new ReplicaSet with its age
      (`store-backend-6cd96cd665`, 0.5 → 1.6 → 26.5 min).
- [x] No file in the lab folder contains the Grafana token or password (checked
      with `grep -F` against the real values of both Secrets and against the
      `glsa_…` pattern: 0 matches across the folder's 15 files). `grep` cannot
      read text rendered inside a PNG, so the 8 images were also checked by eye:
      none of them shows the password or the token.
- [x] The kubectl context is still `kind-kubebolt-dev`; no AKS cluster was
      touched.
