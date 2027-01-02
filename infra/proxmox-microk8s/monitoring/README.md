# Monitoring (ADR-0013)

kube-prometheus-stack in the cluster (namespace `monitoring`), Grafana at
`https://grafana.{tailnet}.ts.net`, and three exporters on the Proxmox host.
30 days of retention. Alerts go to Discord (section 5).

| File | What |
|---|---|
| `values.yaml` | kube-prometheus-stack values (contains `${TAILNET}`: render before use) |
| `host/20-setup-host-exporters.sh` | node_exporter, smartctl_exporter, pve-exporter, ZFS textfile timer, nftables limit; run on the host |
| `host/zfs-metrics.py` | ZFS pool/dataset/snapshot and txg sync-time metrics for the textfile collector |
| `host/21-setup-slow-txg-log.sh`, `host/slow-txg-log.py` | Temporary: journal line per slow `rpool` txg sync (ADR-0013 Update 2026-11-26) |
| `nodes/` | `dqlite-metrics.yml` + `dqlite-locks.sh`: dqlite lock-error counter on the control-plane nodes (ADR-0013 Update 2026-11-25) |
| `dashboards/` | Exported Grafana dashboards as ConfigMaps (empty until the "Server overview" dashboard is built). The Postgres ones are applied by Flux, in `clusters/homelab/infra/dashboards/` |

**Chart version:** `92.13.1` (app v0.94.1), picked 2026-10-26. Always pass `--version`.

## Lock-error telemetry (2026-11-25)

```bash
# 1. Flux PodMonitor: merged to main, Flux applies it (clusters/homelab/infra/).
# 2. dqlite counter on cp1-3, then mount it into node-exporter:
(cd infra/proxmox-microk8s/ansible && ansible-playbook -i inventory.ini ../monitoring/nodes/dqlite-metrics.yml)
scripts/render.sh
helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring -f .rendered/infra/proxmox-microk8s/monitoring/values.yaml --version 92.13.1
# 3. txg metrics: redeploy the host script
scp infra/proxmox-microk8s/monitoring/host/zfs-metrics.py root@pve:/root/monitoring-host/ \
  && ssh root@pve 'bash /root/monitoring-host/20-setup-host-exporters.sh'
```

Check: `dqlite_database_locked_total` (3 series), `zfs_pool_txg_sync_seconds_max`
and `gotk_reconcile_duration_seconds_count` in Prometheus.

**Slow-txg log (2026-11-26, temporary).** Journal line for each `rpool` txg
sync of 0.25 s or more (`THRESHOLD=…` to change it). Removal commands are in
the setup script's header.

```bash
scp infra/proxmox-microk8s/monitoring/host/{slow-txg-log.py,21-setup-slow-txg-log.sh} root@pve:/root/monitoring-host/ \
  && ssh root@pve 'bash /root/monitoring-host/21-setup-slow-txg-log.sh'
# Read both sides in UTC:
ssh root@pve 'journalctl -u slow-txg-log --utc -o cat --since "3 days ago"'
ssh ubuntu@192.168.1.20 'sudo journalctl -u snap.microk8s.daemon-k8s-dqlite --utc -o short-iso-precise --since "3 days ago" | grep "database is locked"'   # also .21, .22
```

## 1. Host exporters

From WSL, in the repo root:

```bash
scp -r infra/proxmox-microk8s/monitoring/host root@pve:/root/monitoring-host
ssh root@pve 'bash /root/monitoring-host/20-setup-host-exporters.sh'
```

The script ends with local checks; every line should show a non-zero count.
Then check the firewall from both sides:

```bash
ssh ubuntu@192.168.1.20 'curl -s --max-time 5 192.168.1.10:9100/metrics | grep -m3 zfs_pool'   # works
curl -s --max-time 5 192.168.1.10:9100/metrics                                                  # times out
```

If the Proxmox firewall is enabled at node level, it also has to allow TCP
9100, 9221 and 9633 from `192.168.1.20–.24`.

The PVE token is created once and lives only in `/etc/prometheus/pve.yml` on
the host. To rotate: delete that file and re-run the script.

pve-exporter is pip-installed and not updated by `apt upgrade`:

```bash
ssh root@pve '/opt/pve-exporter/bin/pip install -U prometheus-pve-exporter && systemctl restart pve-exporter'
```

## 2. Cluster (from WSL)

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus-community/kube-prometheus-stack     # note the version above

kubectl create namespace monitoring
read -rsp 'Grafana admin password: ' GF_PW; echo
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin --from-literal=admin-password="$GF_PW"
unset GF_PW

# Entra sign-in: the Grafana pod won't start without this Secret (section 4).
# Needs site.env loaded: set -a; . ./site.env; set +a
az ad app credential reset --id "$ENTRA_GRAFANA_CLIENT_ID" --display-name grafana \
  --years 2 --query password -o tsv | tr -d '\n' \
  | kubectl -n monitoring create secret generic grafana-entra \
      --from-file=client-secret=/dev/stdin

scripts/render.sh      # writes .rendered/… with the real values from site.env
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring -f .rendered/infra/proxmox-microk8s/monitoring/values.yaml \
  --version 92.13.1
```

## 3. Verify

```bash
kubectl -n monitoring get pods -o wide        # prometheus on wk2, all Running
kubectl -n monitoring get pvc                 # prometheus 20Gi + grafana 1Gi, Bound
kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090
# http://localhost:9090/targets: every job up, including pve-node, pve-smartctl, pve
```

Then open `https://grafana.{tailnet}.ts.net`. The *Homelab* folder holds
Node Exporter Full and Proxmox via Prometheus; the chart's Kubernetes
dashboards sit under *General*.

Useful queries for the overview dashboard:

```promql
zfs_pool_capacity_percent
zfs_dataset_used_bytes{dataset=~"hdd-mirror/k8s|hgst/bulk|hgst/backup/.*"}
time() - zfs_dataset_newest_snapshot_timestamp_seconds     # snapshot / syncoid age
node_systemd_unit_state{state="failed"} == 1
smartctl_device_temperature
pve_up
```

## 4. Entra ID sign-in

"Sign in with Microsoft" uses the app registration *Grafana homelab*
(single tenant, redirect URI `https://grafana.{tailnet}.ts.net/login/azuread`,
assignment required). `ENTRA_TENANT_ID` and `ENTRA_GRAFANA_CLIENT_ID` are in
`site.env`; the client secret is only in the Secret `grafana-entra`.

**Access:** Entra admin center → Enterprise applications → *Grafana homelab* →
Users and groups. Assign a user `Admin`, `Editor` or `Viewer`. Roles sync at
each login, so don't change them in Grafana. Group assignment needs Entra ID P1.

**Break-glass:** the local admin from `grafana-admin` still works on the login
form.

**Rotate the secret** (expires 2028-10-31; logins fail after that). Load
`site.env` first, then:

```bash
az ad app credential reset --id "$ENTRA_GRAFANA_CLIENT_ID" --display-name grafana \
  --years 2 --query password -o tsv | tr -d '\n' \
  | kubectl -n monitoring create secret generic grafana-entra \
      --from-file=client-secret=/dev/stdin --dry-run=client -o yaml \
  | kubectl apply -f -
kubectl -n monitoring rollout restart deploy/kube-prometheus-stack-grafana
```

## 5. Alerts to Discord

Alertmanager posts to the same channel as Flux. Only alerts with the label
`notify: discord` are sent; everything else, including the chart's own rules, is
only visible in Prometheus. Our rules are applied by Flux from
`storage-manager-alerts.yaml` and `postgres-alerts.yaml` in `clusters/homelab/infra/`.

Set up once. The Secret comes first, as the Alertmanager pod doesn't start without it.
It copies the webhook that Flux uses, without showing it:

```bash
kubectl -n flux-system get secret discord-webhook -o jsonpath='{.data.address}' | base64 -d \
  | sed 's#/slack$##' | tr -d '\n' \
  | kubectl -n monitoring create secret generic alertmanager-discord --from-file=url=/dev/stdin
scripts/render.sh
helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring -f .rendered/infra/proxmox-microk8s/monitoring/values.yaml --version 92.13.1
```

Check, and send a test message (arrives after about 30 seconds, and a "Resolved" some
minutes later):

```bash
kubectl -n monitoring get pods -l app.kubernetes.io/name=alertmanager   # 2/2 Running
kubectl -n monitoring get prometheusrule storage-manager postgres
kubectl -n monitoring exec alertmanager-kube-prometheus-stack-alertmanager-0 -c alertmanager -- \
  amtool alert add Test notify=discord --annotation='summary="Test of the alerts"' \
  --alertmanager.url=http://localhost:9093
```

Silence an alert during planned work:

```bash
kubectl -n monitoring exec alertmanager-kube-prometheus-stack-alertmanager-0 -c alertmanager -- \
  amtool silence add alertname=StorageManagerDown --duration=2h --author=me --comment='planned' \
  --alertmanager.url=http://localhost:9093
```

## Upgrade

```bash
scripts/render.sh
helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring -f .rendered/infra/proxmox-microk8s/monitoring/values.yaml \
  --version <NEW_VERSION>
```

Read the chart's upgrade notes first: major versions sometimes need CRDs
applied by hand.

## Removal

`helm uninstall kube-prometheus-stack -n monitoring` keeps the CRDs and the
PVs (`local-path-retain`). Delete those by hand if wanted. On the host:
`systemctl disable --now pve-exporter smartctl_exporter prometheus-node-exporter zfs-metrics.timer exporters-firewall`.
