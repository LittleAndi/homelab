# homelab — Home Server Decision Records and Infrastructure

Architecture Decision Records (ADRs) for the home server build. Each ADR
captures context, decision, alternatives and consequences *at the time*.
When a decision changes, update its **Status** and add a dated
`## Update` note, or write a new ADR. Don't rewrite history.

| # | Decision | Status |
|---|---|---|
| [0001](adr/adr-0001-hardware-platform.md) | Hardware platform (board, CPU, Jonsbo N6) | Accepted |
| [0002](adr/adr-0002-operating-system.md) | Linux over Windows | Accepted — distro settled by 0008 |
| [0003](adr/adr-0003-retire-firmware-raid.md) | Retire firmware RAID; rely on Azure backup | Accepted |
| [0004](adr/adr-0004-storage-pooling.md) | mergerfs pooling, SnapRAID deferred | Superseded by 0008 |
| [0005](adr/adr-0005-storage-tiering.md) | SSD for system/DB, HDD for bulk data | Accepted — implemented via 0008 |
| [0006](adr/adr-0006-container-platform.md) | Podman | Superseded by 0008 |
| [0007](adr/adr-0007-application-stack.md) | Compose stack, Tailscale+Caddy, observability | Superseded by 0010 |
| [0008](adr/adr-0008-proxmox-zfs-microk8s.md) | Proxmox VE + ZFS + 5-VM MicroK8s | Accepted — deployed 2026-09-21; workers 4 → 3 GB 2026-10-27 (cluster 15 GB); host updated 2026-10-31; Entra ID sign-in realm 2026-10-31; first real power-off and start 2026-11-12/13; PVE 9.3.1 and node kernels 7.0.0-56 2026-12-26 |
| [0009](adr/adr-0009-storage-expansion-hba.md) | IT-mode HBA for SATA expansion; disk inventory | Accepted — **LSI 9300-8i** (instead of 9211-8i) installed 2026-10-20; 2× used IronWolf 8 TB (instead of 6 TB) installed 2026-10-28, role in 0017 |
| [0010](adr/adr-0010-nextcloud-microk8s-deployment.md) | Nextcloud on MicroK8s: like-for-like move, Helm chart + own MariaDB, Tailscale operator | **Accepted — migrated 2026-09-26; on 35.0.2 (PHP 8.5.12) since 2026-10-23** |
| [0011](adr/adr-0011-snapshots-backup-hgst.md) | Sanoid snapshots, HGST pool for local backup + bulk data (SMB), Azure from snapshot | Accepted — implemented 2026-09-26; Azure sync since 2026-10-26 |
| [0012](adr/adr-0012-home-assistant-vm.md) | Home Assistant OS VM (110) with Z-Wave + Zigbee sticks; host scripts, NFS backups | Accepted — **VM deployed 2026-10-24** (HA 2026.10.3, Tailscale Serve, NFS backups); radios not set up yet |
| [0013](adr/adr-0013-monitoring.md) | Monitoring: kube-prometheus-stack in the cluster (Grafana via Tailscale), exporters on the host; 30 d, alerts to Discord | Accepted — **deployed 2026-10-26** (chart 92.13.1); Entra ID sign-in 2026-10-31; alerts to Discord 2027-01-02 |
| [0014](adr/adr-0014-public-git-repo.md) | Public git repo `homelab`; site values in gitignored `site.env`, placeholders in git; pre-commit guard rails | Accepted — **public since 2026-10-24** (MIT) |
| [0015](adr/adr-0015-host-notifications-discord.md) | Host notifications: Proxmox notification system → Discord webhook; smartd/zed/failed backup units via mail to root | Accepted — deployed 2026-10-26; Discord only |
| [0016](adr/adr-0016-docker-sandbox-vm.md) | Sandbox VM (111) for Docker Sandboxes (`sbx`, microVMs): 2 GB, on demand, firewalled off the LAN and tailnet | Accepted — deployed 2026-10-27 |
| [0017](adr/adr-0017-ironwolf-mirror-bulk-backup.md) | IronWolf 8 TB ZFS mirror `tank` for bulk media and backups; off-site per dataset (only `tank/archive`) | Accepted — **`tank` created 2026-10-29**; `[media]` share 2026-12-09 |
| [0018](adr/adr-0018-flux-gitops-oci.md) | GitOps with Flux from signed OCI artifacts in GHCR: infra in this repo, app manifests in app repos, `main` deploys automatically | Accepted — **Flux installed 2026-11-21**; stockstalker deployed by Flux since 2026-11-21; pricewatch deployed by Flux since 2026-11-29; wake-well deployed by Flux since 2027-01-01 |
| [0019](adr/adr-0019-public-apps-cloudflare-tunnel.md) | Public apps through Cloudflare Tunnel, one tunnel per app in its own namespace; all else stays tailnet-only | Accepted — **stegtavling deployed 2026-12-27** (first public app); **storage-manager deployed 2027-01-01** on a test hostname, test environment next |

## Open items

- **ADR-0019**: `stegtavling` (third Flux tenant, first public app) deployed
  and verified 2026-12-27. Pod Security `restricted` live and backups checked
  2026-12-28. Left: check that a copy reaches the off-site backup; test a
  restore.
- **ADR-0018**: Flux v2.10.1 installed 2026-11-21 (`homelab-flux` synced,
  signature verified, Discord alerts); **stockstalker deployed by Flux**
  since 2026-11-21 (a merge to its `main` deploys); tenants
  locked down from `cluster-admin` 2026-12-28 (tested); pull secrets via
  `scripts/ghcr-pull.sh`. Left: make public app repos' GHCR images public
  as they're added; renew the GHCR PAT before its expiry (date in
  the password manager; a new PAT per new private app); **pricewatch** (second tenant, 2026-11-29): deployed
  by Flux, a manual collection and backup verified, scheduled runs checked
  2026-12-26 (last three days complete); left: check that a dump reaches the
  off-site copy, test a restore on
  the cluster, alert on failed or missed Jobs; later decide on `HelmRelease`s
  for the Helm-installed apps. **wake-well** (tailnet only; sleep logs
  on `nfs-client`, one file per person, since 2027-01-01) deployed by Flux
  2027-01-01, opens over Tailscale; left: check that it doesn't open with Tailscale
  off, that a log file reaches the off-site copy, and test a restore.
- **ADR-0017**: ZFS mirror `tank` (`media` no off-site, `archive` off-site,
  `backup`) decided 2026-10-28; created 2026-10-29 (datasets, Sanoid). `tank/nosnap` + `[nosnap]` share added;
  `[media]` share for `tank/media` added 2026-12-09;
  `hgst/bulk` + `[bulk]` kept for now. Left: old container is Hot, 1,139 GB in 3.85M files (~209
  kr/month): listed 2026-10-28; unwanted files deleted, first batch
  2026-12-04, more 2027-01-01/02, checked and deleted from Azure:
  **~397 GB left, none of it home yet**; January's free allowance is used up;
  budget by the billed meter, not Azure Monitor); prune more if wanted, then
  free months or a paid batch for the rest. Second account
  `{docs-azure-account}`: ~277 GB left, ~95 GB of it not home; the rest stays
  until `tank/archive` has a verified off-site copy
  (ADR-0017 §7, log each batch);
  sort irreplaceable data into `tank/archive`, pick its Azure tier, extend
  the off-site sync; delete the old migration container (ask first);
  decide what goes in `tank/backup`.
- **ADR-0016**: sandbox VM 111 deployed 2026-10-27, all isolation checks
  passed; tailnet allow-all narrowed to members; on the tailnet as
  `tag:sandbox` since 2026-10-28; workload is Docker Sandboxes (`sbx`,
  Docker Engine removed); agent pushes branches with a per-sandbox token,
  PRs from the workstation (`main` protected); first `sbx run claude
  --clone` trial 2026-10-28 fits in 2 GB for docs/git work. Left: renew the
  `claude-homelab` token by 2026-11-27; VM-level memory during a session,
  3 GB if a build needs it; phone apps away from home; keep or drop the LAN SSH rule
  (DHCP reservation for `{workstation-ip}` if kept). A trial agent UI was
  exposed as a Tailscale Service on 2026-12-17 and removed the same day; the recipe
  is kept in ADR-0016.
- **ADR-0015**: Discord notifications live 2026-10-26 (smartd, zed, failed
  backup units, Proxmox jobs); `default-matcher` (mail) disabled. Nothing
  left.
- **ADR-0014**: public since 2026-10-24 with secret scanning + push
  protection (MIT). Left: connect the repo to the Project (GitHub
  integration) and remove the hand-uploaded docs; retire `NAS/adr`,
  `NAS/infra`, `NAS/README.md` in Nextcloud. (Token rotated and first
  `backup-local.sh` run 2026-10-25.)
- **ADR-0013**: deployed 2026-10-26 (chart 92.13.1, all 32 targets up,
  Grafana on the tailnet). Left: build the "Server overview" dashboard and
  export it as a ConfigMap; rotate the Entra client secret by 2028-10-31
  (sign-in added 2026-10-31). (Dashboard revisions pinned 2026-10-26.)
  Alerts for storage-manager and node disks to Discord installed
  and tested 2027-01-02. Left: deploy `postgres-exporter` and check its dashboards;
  decide on a check from outside. The other Postgres databases (pricewatch,
  stockstalker) got the same alerts and dashboards 2027-01-02. Left: merge their exporters.
  2026-11-26: lock-error telemetry live; first 35 h don't point to Sanoid as
  the main cause (timers unchanged), slow `rpool` syncs look like one
  contributor. Left: see the ADR-0008 dqlite item.
- **ADR-0012**: VM, static IP (.25), Tailscale Serve and NFS backups done
  2026-10-24. Left: store the HA backup encryption key; choose ZHA or
  Zigbee2MQTT; Z-Wave JS + Z-Stick NVM backup before pairing; USB extension
  cables. (`:8123` → port 80 in the docs fixed 2026-10-25.)
- **ADR-0011**: snapshots, HGST backup copy, SMB share and the nightly
  Azure sync are live (first upload 2026-10-26: 207 GiB, verified, restore
  tested). Left: confirm the 2026-10-27 03:00 UTC run is incremental;
  check the daily snapshot is back at 01:30 UTC (the DST night's ran at
  02:00).
- **ADR-0010**: on 35.0.2 since 2026-10-23; MariaDB tuned (512M buffer
  pool, 256M redo log). Left: recheck the buffer pool hit rate after a few
  days; pin the chart version
  (always `helm upgrade … --version 9.3.0` until then); back up `config/`
  before major upgrades (the app volume isn't snapshotted); decommission
  the Podman stack on `{workstation}` (unblocked: Azure sync runs since 2026-10-26);
  optional Redis/Valkey. (Observability follow-up: ADR-0013.)
- **ADR-0008 (VM RAM, 2026-10-27)**: workers cut to 3 GB via `qm set`
  (host available 6.2 → 8.0 GiB); `terraform plan` clean, backup run.
  Left: grow a node again if Grafana shows it tight. Host zram: optional,
  not decided.
- **ADR-0008 (updates, 2026-10-31)**: host packages and kernel 7.0.14-26 done;
  `scripts/graceful-shutdown.sh` replaces the host's copy. 2026-12-26: host on
  PVE 9.3.1 and kernel 7.0.14-36, nodes on 7.0.0-56. Left: find out what
  interrupts traffic between the nodes after a host package install (kubelets
  missed pod deletions 2026-10-31 and 2026-12-26); the script checks
  cluster health first since 2026-12-26.
- **ADR-0008 (dqlite, 2026-11-21)**: "database is locked" in kubelite on
  the control plane every day, rising on cp1 15 → 58/day (Nov 14–20),
  surfaced by a Flux alert. Left: find the cause (disk latency on the
  NVMe, cp memory at 3 GB, leader load) before it turns into failed writes.
  2026-11-26 (ADR-0013 Update): about half the errors fall near `rpool` txg
  syncs of 0.25 s or more, but the txg metric had a clock bug and missed
  many txgs (fixed), so that figure isn't reliable. `slow-txg-log` runs on
  the host since 2026-11-26. Next: compare it with the dqlite journals (from
  about 11-29); check dqlite leader changes and snapshots. 2026-12-26: cp1 down
  to 0–18 a day since 12-16; a burst on cp2 during parallel package downloads.
- **ADR-0008 (power-off, 2026-11-13)**: first real `poweroff` (2026-11-12) and
  `start` (2026-11-13) with `scripts/graceful-shutdown.sh`; both worked as
  written. `reboot` ran for real 2026-12-26 and needed `--force` (stuck pod).
  Health check added the same day. Left: confirm it at the next host reboot.
- **ADR-0008 (Entra ID, 2026-10-31)**: realm `entra` added, `root@pam` kept as
  the fallback; login confirmed. Left: rotate the client secret by 2028-10-31.
- **ADR-0009**: HBA (9300-8i, IT mode) installed 2026-10-20; the Seagate on it
  passed an extended self-test. Left: check HBA heatsink temperature; role
  for the Samsung 512GB SSD (Seagate = `scratch` since 2026-10-29); GPU use. Disk
  letters shifted with the HBA: use `/dev/disk/by-id/…`, not `sdX`.
- **ADR-0009 (IronWolf 8 TB, 2026-10-28)**: two used ST8000VN004 installed,
  verified empty, SMART clean; extended self-tests passed 2026-10-29,
  baselines saved (burn-in skipped). Left: scheduled smartd self-tests / temperature limits.
  (Role: ADR-0017.)

## Using this repo

Site-specific values (tailnet name, account names, disk serials, …) are not in
git. Docs show them as `{placeholders}`; config that needs the real value uses
`${KEY}`. Both map to keys in `site.env` (ADR-0014).

```bash
cp site.env.example site.env          # fill in real values (gitignored)
pipx install pre-commit && pre-commit install
scripts/render.sh                     # .rendered/… = config with real values
helm upgrade … -f .rendered/infra/proxmox-microk8s/<app>/values.yaml
scripts/backup-local.sh               # copy local-only files to LOCAL_BACKUP_DIR
```

Local-only, gitignored: `site.env`, `terraform.tfvars`, `*.tfstate*`,
`.terraform/`, `infra/proxmox-ha/backup/`, `*.local.yaml`, `*.local.md`, `.rendered/`.
Secrets are never in files at all: they go into Kubernetes Secrets from the
command line or stay on the host.

## Way of working

Where each kind of information lives (ADR-0014):

| What | Master | Mirror |
|---|---|---|
| ADRs, README, `infra/`, `scripts/` | **This git repo** (changes via Claude Code in WSL, see `CLAUDE.md`) | `adr/` + README synced into the Claude Project via its GitHub integration (press Sync after a push) |
| Site values, tfvars, tfstate, device backups | `site.env` and local files in the clone | `LOCAL_BACKUP_DIR` in Nextcloud; tokens in the password manager |
| Manuals, superseded copies | Nextcloud `NAS/reference/`, `NAS/_archive/` | — |
| Current status, loose ends | Project memory | Short notes only. Decisions go in an ADR |

Rules:

1. **A decision made in chat gets written up as an ADR in the same session**
   and committed here. A decision reached in a Project chat is handed to
   Claude Code to write up; the Project only ever syncs from the repo.
2. **The repo is the master copy.** If the Project differs, the repo wins.
3. Memory never holds a decision on its own. If it matters later, it goes in an ADR.
4. New ADRs: next number, `adr/adr-NNNN-short-name.md`, add a row above.
5. A new identifying value goes into `site.env` (and its key into
   `site.env.example`) **before** it's used anywhere; the pre-commit hook only
   blocks values it knows.

### Layout

```
homelab/
├── README.md
├── adr/
├── infra/
│   ├── proxmox-microk8s/             ← ADR-0008: scripts, Terraform, Ansible
│   ├── proxmox-microk8s/nextcloud/   ← ADR-0010: runbook, values.yaml, mariadb.yaml,
│   │                                    pvcs.yaml, loader-pod.yaml, storageclass, dump cronjob
│   ├── proxmox-microk8s/monitoring/  ← ADR-0013: runbook, values.yaml, host exporters
│   ├── proxmox-ha/                   ← ADR-0012: HAOS VM + backup scripts, README
│   └── proxmox-sandbox/              ← ADR-0016: sandbox VM + guest setup scripts, README
├── clusters/homelab/                 ← ADR-0018: Flux (flux-system, infra, tenants), install runbook
├── CLAUDE.md                         ← rules for Claude Code in this repo
├── scripts/                          ← ADR-0014: render.sh, check-site-values.sh, backup-local.sh;
│                                        ADR-0008: graceful-shutdown.sh; ADR-0018: ghcr-pull.sh, sync-site-values.sh
├── site.env.example                  ← keys + placeholder map (site.env itself is gitignored)
└── .pre-commit-config.yaml           ← gitleaks + site-value check
```

## Licence

[MIT](LICENSE), for both the code and the docs.
