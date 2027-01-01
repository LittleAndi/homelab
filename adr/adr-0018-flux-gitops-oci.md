# ADR-0018: GitOps Deploys with Flux from OCI Artifacts

**Status:** Accepted 2026-11-21 — **Flux installed 2026-11-21**; **stockstalker deployed by Flux since 2026-11-21** (first tenant); **pricewatch deployed by Flux since 2026-11-29** (second tenant); **wake-well deployed by Flux since 2027-01-01**
**Date:** 2026-11-21

## Context

Apps built on GitHub should reach the MicroK8s cluster (ADR-0008) without a
manual step. Today:

- `stockstalker` (private repo `stock-stalker`) builds images to GHCR on
  every push to `main` (`:main` and `:sha-<short>`), but deploying is a
  hand-run `kubectl apply -k deploy/k8s` plus `rollout restart`. Images
  track `:main` with `imagePullPolicy: Always`, so a pod restart can change
  the version unannounced. The `batch` CronJob has been in
  `ImagePullBackOff` since 2026-11-18 without anyone noticing.
- Nextcloud (ADR-0010), monitoring (ADR-0013), the Tailscale operator and
  the NFS provisioner are Helm releases installed by hand (CLAUDE.md rule 3).
- The API server is reachable only through the Tailscale operator's proxy
  (ADR-0010 update 2026-09-25); nothing in the cluster is open inbound.
- The cluster has 15 GB; on 2026-11-20 each node used 47–52%
  (1.35–1.52 GiB of ~2.9).
- This repo is public (ADR-0014); site values are `${KEY}` placeholders.

Wanted: a push to an app's `main` deploys automatically; infrastructure
stays in this repo, app-specific manifests stay with the app; the cluster
pulls OCI artifacts rather than needing access to GitHub repos.

## Decision

### 1. Flux, pull-based

- **Flux v2.10.1**, controllers **source-controller,
  kustomize-controller, notification-controller** only. No
  helm-controller (the Helm releases stay manual for now, §7) and no
  image-reflector/automation controllers (CI pins the tag, §2).
- Installed once from WSL with the pinned `flux` CLI (`flux install
  --components=…`); the same manifests are exported to
  `clusters/homelab/flux-system/` so Flux manages its own upgrades from
  then on. **Not `flux bootstrap github`**: that needs a deploy key and
  write access to the repo.
- The cluster only makes outbound requests (to GHCR). No inbound path, no
  cluster credentials in GitHub.

### 2. OCI artifacts in GHCR, no Git access from the cluster

Every Flux source is an `OCIRepository`. GitHub Actions packages the
manifests with `flux push artifact` and the cluster never clones a repo.

| Artifact | Built by | Content | Visibility |
|---|---|---|---|
| `ghcr.io/littleandi/homelab-flux` | this repo, on push to `main` touching `clusters/**` | `clusters/homelab/` | public (repo is public) |
| `ghcr.io/littleandi/<app>-deploy` | the app repo's image workflow, after the images | `deploy/k8s/` with image tags set to `sha-<short>` | same as the app repo |

- Each push is tagged `sha-<short>` (immutable) and then `main` (moving).
  `OCIRepository` follows `ref.tag: main` every 2 minutes and reconciles
  when the digest changes. **That is the auto-deploy on `main`.**
- The app workflow runs `kustomize edit set image …:sha-<short>` in its
  checkout before pushing, so the artifact pins exact images. The app repo
  is never written back to, and `imagePullPolicy: Always` / `:main` go
  away.
- **Signed and verified.** Workflows sign with cosign keyless
  (`id-token: write`). Each `OCIRepository` has `verify.provider: cosign`
  with `matchOIDCIdentity`: issuer `https://token.actions.githubusercontent.com`,
  subject that repo's workflow on `refs/heads/main`. A leaked GHCR write
  token alone can't deploy, and a branch build can't either.

### 3. Split: infrastructure here, close-to-app in the app repo

**This repo, `clusters/homelab/`:**

- `flux-system/`: Flux components, the root `OCIRepository` +
  `Kustomization` for `homelab-flux`, notifications (§5).
- `infra/`: Namespaces, and per app a `ServiceAccount` `flux` in the app
  namespace bound to the built-in `admin` ClusterRole by a RoleBinding.
- `tenants/<app>.yaml`: the app's `OCIRepository` and `Kustomization`.

**App repo, `deploy/k8s/`:** Deployments, StatefulSets, Services,
CronJobs, PVCs, ConfigMap generators, Ingress. **Not** Namespaces,
Secrets or cluster-scoped objects.

Tenant `Kustomization`:

- `serviceAccountName: flux` and `targetNamespace: <app>`. With only
  `admin` in its own namespace, an app artifact can't touch other
  namespaces or cluster-scoped objects, whatever it contains.
- `prune: true`, `wait: true`, `timeout: 5m`, `interval: 10m` (drift
  correction).
- **Objects holding data** (PVCs, the Postgres StatefulSet) are annotated
  `kustomize.toolkit.fluxcd.io/prune: disabled` in the app repo, so a bad
  or empty artifact can't delete them. (`local-path-retain` and
  `nfs-client` `archiveOnDelete` are the second layer.)

### 4. Site values and secrets

- **Homelab `Kustomization`s** use `postBuild.substituteFrom` ConfigMap
  `site-values` in `flux-system`, so files in `clusters/` keep `${KEY}`
  placeholders exactly as elsewhere (ADR-0014). The ConfigMap is created
  from the "rendered into config" keys of `site.env` by a new
  `scripts/sync-site-values.sh` (strips the quotes `kubectl
  --from-env-file` would keep). Re-run it whenever `site.env` changes.
- **Tenant `Kustomization`s get no `postBuild`.** Flux replaces undefined
  `${var}` with an empty string, which would break shell scripts in app
  manifests (e.g. stockstalker's `postgres-backup` uses `${out}`).
- **Secrets stay out of band**: `kubectl create secret` with `read -rs`,
  or the app's own script (`create-secrets.sh`). Flux never holds or
  generates a secret.
- **GHCR read access:** a classic PAT with `read:packages` (GHCR doesn't
  take fine-grained tokens), as docker-registry secret `ghcr-flux` in
  `flux-system` for the private `OCIRepository`s. Image pulls keep the
  per-namespace `ghcr-pull` secret. Expiry date in the password manager.

### 5. Failed reconciliations go to Discord

notification-controller `Provider` type `discord` (webhook URL from a
Secret created on the command line) and an `Alert` on severity `error`
for all `Kustomization`s and `OCIRepository`s. Same channel as ADR-0015,
so a failed deploy doesn't sit silent like the `batch` pull did.

### 6. Rollback and manual work

- Normal: revert in the app repo; the new artifact deploys.
- Fast: `flux tag artifact oci://…-deploy:sha-<old> --tag main`; the next
  push to `main` moves the tag forward again.
- Hands-on work: `flux suspend kustomization <app>`, then `resume`.
  Without suspending, Flux reverts `kubectl` edits to managed objects
  within `interval`.

### 7. Rollout

1. Install Flux, add `clusters/homelab/`, the homelab artifact workflow,
   `site-values`, `ghcr-flux`, Discord; apply the root sync once by hand.
2. `stockstalker` first: the Namespace moves here (out of the app's
   kustomization), the deploy job and prune annotations go into the app
   repo. Flux adopts the existing objects by server-side apply; the
   ConfigMap hash is unchanged, the switch to `sha-` tags rolls `api` and
   `host` once.
3. Further apps follow the same pattern (`tenants/<app>.yaml` + namespace).
4. Nextcloud, monitoring, the operator and the NFS provisioner **stay
   manual Helm** (CLAUDE.md rule 3). Moving them to `HelmRelease`s
   (adds helm-controller) is a later Update to this ADR.

## Alternatives considered

- **Push from GitHub Actions** (`tailscale/github-action`, `tag:ci`,
  `kubectl` through the operator proxy): quick, but puts a tailnet OAuth
  client and broad cluster access in GitHub, and corrects no drift.
- **Argo CD:** 2–3× the memory of Flux; its UI isn't needed here.
- **Flux `GitRepository`:** needs a deploy key per private app repo. The
  public homelab repo would work without credentials, but one source type
  for everything is simpler, and the artifact is the reviewed, signed
  output of CI.
- **Flux image automation:** writes tag bumps back to git and needs two
  more controllers; pinning the tag inside the artifact does the same.
- **All manifests in this repo:** every app change would need a second
  PR here.

## Consequences

- A merge to an app's `main` is live within minutes. Objects managed by
  Flux are changed through git, not `kubectl apply`.
- GitHub Actions and GHCR are in the deploy path. If either is down,
  nothing new deploys; the cluster keeps running what it last applied.
- ~150–250 MiB more on the cluster for three controllers.
- A PAT to renew, plus the Discord webhook and `site-values` to keep in
  sync with `site.env`.
- stockstalker's `docs/operations/kubernetes.md` (manual apply) needs
  updating when it moves.

## Verification (after rollout)

- `flux check`; `flux get sources oci -A` and `flux get kustomizations -A`
  all Ready, showing the signed `sha-` revision.
- A trivial change pushed to an app's `main` is running within ~5 minutes.
- An unsigned artifact pushed by hand to `:main` is rejected (verification
  failure, alert in Discord).
- The tenant's service account can't create a cluster-scoped object or
  anything in another namespace (`kubectl auth can-i --as
  system:serviceaccount:<app>:flux …`).
- A `kubectl` edit to a managed Deployment is reverted.

## Update 2026-11-21: pull secrets — public images where possible, one script for the rest

Pull secrets are per namespace, so with more apps a token rotation means
updating every copy; that is how the `batch` outage happened (below).

- **Public app repo → public GHCR images**, no pull secret in its
  namespace.
- **Private apps:** their namespace carries the label
  `homelab/ghcr-pull=true` (set in `clusters/homelab/infra/` once Flux
  runs; by hand with `kubectl label` until then). `scripts/ghcr-pull.sh`
  asks for the token once (`read -rs`, or `GHCR_TOKEN` from the password
  manager CLI), checks it against the GitHub API, then writes `ghcr-pull`
  into every labelled namespace and `ghcr-flux` into `flux-system`. One
  classic PAT (`read:packages` only) serves both. Rotation is one command;
  the token is never a command-line argument.
- **Rejected:** credentials in containerd on all nodes (token on 5 disks,
  every namespace can pull private images, unclear support in
  containerd 2.x); Reflector/Kyverno/External Secrets (another controller
  for one namespace so far); the `gh` CLI's own token (`repo` and more
  scopes, stored in the cluster). GitHub has no API to create PATs, so
  creating the token stays a manual step in the web UI.

**Incident, 2026-11-18 → 2026-11-20:** `stockstalker`'s `ghcr-pull` PAT
(created 2026-10-18, 30 days) expired 2026-11-17; GHCR answered
`403 DENIED`. The `batch` CronJob sat in `ImagePullBackOff` from the
2026-11-18 22:00 run and `concurrencyPolicy` held back the next two
nights. `api` and `host` kept running from cached images. New PAT applied
2026-11-20 23:28 UTC; the stuck run completed 23:31 UTC (31/31 tickers).
The 2026-11-19 and -20 runs were not backfilled. Expiry of the new token is
in the password manager; §5's Discord alert would have caught this.

## Update 2026-11-21: `clusters/homelab/` written (not installed)

Details settled while writing the files:

- **Two Kustomizations from the root artifact:** `flux-system` (Flux's
  own components and sync, **no** `postBuild`: the CRDs contain literal
  `${var}` text) and `infra` (Namespaces, tenant RBAC, Discord alerts;
  `postBuild` from `site-values`, `wait`, `timeout: 5m`). Tenants get
  their own `tenants` Kustomization when the first one is added.
- **Namespaces** in `infra/` carry `kustomize.toolkit.fluxcd.io/prune:
  disabled`, like the data objects in app repos.
- The homelab `OCIRepository` also uses `ghcr-flux` until the
  `homelab-flux` package is made public (GHCR may create it private).
- The workflow checks that every kustomization under `clusters/homelab/`
  builds, pushes `sha-<short>`, signs that digest, and only then moves
  `main`, so `main` never points at an unsigned artifact.
- Components exported with `flux install --export` from the checksum-checked
  v2.10.1 CLI: source-controller v1.10.2, kustomize-controller v1.10.2,
  notification-controller v1.10.1.
- New CLAUDE.md rule 9: Flux-managed objects change through git.
- Install runbook: `clusters/homelab/README.md`.

## Update 2026-11-21: Flux installed

Followed `clusters/homelab/README.md`:

- **Workflow:** the first run failed at setup (`sigstore/cosign-installer@v4`
  doesn't exist, no major tag); pinned `v4.1.3` (PR #13). The second run
  pushed `homelab-flux:sha-807062c`, signed it, tagged `main`. GHCR made the
  package **public** (inherited from the repo); `ghcr-flux` stays on the
  root source anyway.
- **Components:** `kubectl apply --server-side` of `gotk-components.yaml`;
  `flux check` passed. Idle use **~60 MiB** for all three controllers
  (18–23 Mi each), well under the estimate. All three landed on wk1 (next
  to MariaDB); fine at this size, watch in Grafana.
- **Secrets/values:** `ghcr-flux` (and `ghcr-pull` refreshed, same PAT) via
  `scripts/ghcr-pull.sh`; `discord-webhook`; `site-values` via
  `scripts/sync-site-values.sh` (6 keys).
- **Root sync** applied 01:38 UTC. Verified:
  - `homelab-flux` Ready with `SourceVerified=True` on
    `main@sha256:b7eab16b…`: Flux 2.10 accepts the cosign v3 keyless
    signature.
  - `flux-system` and `infra` Kustomizations Ready on the same revision.
  - `stockstalker` namespace adopted (label, prune disabled); its pods
    untouched.
  - Tenant RBAC by SubjectAccessReview: `stockstalker:flux` may create
    Deployments, CronJobs, Secrets in `stockstalker`; not in `nextcloud`,
    and no Namespaces, ClusterRoleBindings or StorageClasses.
    **`kubectl auth can-i --as …` is useless through the Tailscale API
    proxy:** it answered "yes" to everything (the proxy's impersonation
    replaces `--as`). Use a SubjectAccessReview, or the break-glass
    `microk8s kubectl` on cp1.
  - Discord: a temporary failing `OCIRepository` produced an error event
    that notification-controller dispatched without error; deleted after.

## Update 2026-11-21: stockstalker as the first tenant (PRs open)

- **Tenant objects live in the app namespace**, not `flux-system`: a
  Kustomization can only use a service account from its own namespace.
  `clusters/homelab/tenants/stockstalker.yaml` puts the `OCIRepository`
  (`stock-stalker-deploy:main`, cosign subject = stock-stalker's
  `images.yml` on `refs/heads/main`) and the `Kustomization` (`flux` SA,
  `targetNamespace`, `prune`, `wait`, 5m timeout, no `postBuild`) in
  `stockstalker`. The source reuses the namespace's `ghcr-pull` secret, so
  `ghcr-flux` is only needed for `homelab-flux`.
- New root Kustomization **`tenants`** (`dependsOn: infra`). The tenant's
  `Kustomization` object is annotated `prune: disabled`: deleting a Flux
  Kustomization garbage-collects everything it applied, so removing the
  file must not take the app with it.
- The `flux-errors` Alert lists each tenant namespace explicitly (`name:
  "*"` only matches the Alert's own namespace).
- stock-stalker side: `images.yml` gains `deploy-artifact` (after the
  image build: pin the three `newTag`s to `sha-<short>`, `kubectl
  kustomize` check, `flux push artifact` without `create-secrets.sh`,
  cosign sign, tag `main`; workflow-level concurrency so `main` never
  moves backwards). `namespace.yaml` removed, `imagePullPolicy: Always`
  dropped, `postgres` StatefulSet and `postgres-backups` PVC
  `prune: disabled`, ops docs switched to `flux suspend`/`resume` around
  manual scaling and restores.
- The first sync rolls `api` and `host` from a ~14-day-old image to the
  current `main` (holdings CSV import, `AVANZA_EXPORT_PATH`); `batch`
  already runs it and already migrated the schema on 2026-11-20.
- Discord delivery confirmed (the 01:39 test alert arrived).

**Seen 2026-11-21:** a Discord alert for `flux-system`, "failed to update
status … database is locked" (dqlite). Not caused by Flux: kubelite on the
control plane logged the same error every day before, rising on cp1 from
15/day (Nov 14) to 58/day (Nov 20); cp3 similar, cp2 low. Flux reconciled
fine and retries the status. Investigation is an ADR-0008 open item.
(The retry at 02:18:06 succeeded; `flux-system` back to Ready.)

## Update 2026-11-21: stockstalker deployed by Flux

stock-stalker #139 merged (squash `183bab8`); its Images run built the
three images and `deploy-artifact` published `stock-stalker-deploy:sha-183bab8`
(private, signed, `create-secrets.sh` not included, all three `newTag`s
pinned) and tagged `main`. Then homelab #15 (`cff92d1`).

- `stockstalker` source `SourceVerified=True` on `main@sha256:2ac79512…`;
  Kustomization Ready, health check passed in 16 s.
- `api` and `host` rolled to `sha-183bab8` (02:46 UTC), `/health` 200.
  Postgres only got the prune annotation, no restart (checked with a
  server-side diff beforehand).
- Schema at head `a6d3f9b2c871` (#140 `fx_rates`), already applied before
  the rollout; `api`'s migrate step had nothing to do.
- `imagePullPolicy` is `IfNotPresent` everywhere: Flux dropped the old
  `kubectl` client-side-apply ownership, so the removed field fell back to
  the default (no manual patch needed, contrary to the expectation).
- The old ConfigMap `stockstalker-paths-tcb89b8t8t` (not in Flux's
  inventory, only referenced by finished Jobs) deleted by hand.
- `flux` CLI v2.10.1 installed in WSL at `~/.local/bin/flux`.

## Update 2026-11-29: pricewatch as the second tenant, namespace first

`pricewatch` (private repo) collects product prices from online stores once a
night. It follows §3 and §7 step 3. Its `Images` workflow publishes
`ghcr.io/littleandi/pricewatch` and the signed, private deploy artifact
`pricewatch-deploy`; both were published 2026-11-29.

What the app artifact will run (its `main` on 2026-11-29): PostgreSQL 17 on
`local-path-retain` (10 Gi, `prune: disabled`), a nightly collection CronJob
(02:15 Europe/Stockholm, 1 h deadline), and a nightly `pg_dump` (03:30
Europe/Stockholm, 14 days kept) to an `nfs-client` PVC (`prune: disabled`).
PostgreSQL requests 128 MiB (limit 512 MiB); each job is limited to 512 MiB or
less. The manifests pass schema validation and a dump and restore was tested
locally. Nothing has run on this cluster, and the collection job's limit hasn't
been checked against a full run.

**Schedules and placement, decided 2026-11-29** (pricewatch PR #2, merged the
same day; they replace the times above):

- **Why the times change.** Azure uploads at 03:00 UTC from the 01:30 UTC daily
  snapshot (ADR-0011), and its scope includes this PVC. A 03:30
  Europe/Stockholm dump is after that snapshot in winter, so the newest off-site
  dump would be a day old. In summer both are at 01:30 UTC, and the snapshot can
  miss that night's finished dump.
- **Both CronJobs in UTC:** collection at 22:00 (latest start 23:00, 1 h
  deadline, so over by 00:00), dump at 00:15 (latest start 01:15). The
  collection starts at 23:00 Swedish time in winter and 00:00 in summer. This
  also avoids 02:15 Europe/Stockholm, which doesn't exist on 2027-03-28.
  The dump has no time limit, so a retry or a slow dump can still miss the
  snapshot.
- **PostgreSQL prefers the workers** (preferred node affinity on
  `node.kubernetes.io/microk8s-worker`), without requiring one: it can still
  start on a control-plane node. The `local-path-retain` volume keeps it on the
  node it first lands on, so check that at the first deploy.

**Namespace first, tenant later.** The tenant's source needs `ghcr-pull` and its
pods need the database Secret. Both can only be created once the namespace
exists, so adding the tenant at the same time would alert until they do.
(stockstalker's tenant also came later, but it waited for the app's artifact;
its namespace already existed.)

1. This change: Namespace (labelled `homelab/ghcr-pull=true`), `flux` service
   account and RoleBinding, and the namespace in the `flux-errors` Alert.
2. By hand: `scripts/ghcr-pull.sh`, then `deploy/create-secrets.sh` in the
   pricewatch repo (Secret `pricewatch-db`; the password goes in the password
   manager).
3. A second PR: `tenants/pricewatch.yaml`, with cosign subject
   `images.yml@refs/heads/main` of the pricewatch repo.
4. Verify: one collection job and one backup started by hand (pricewatch
   `deploy/README.md`).

`flux-errors` covers reconciliation only. A failed collection or backup Job
doesn't alert (ADR-0013 has no alerts), as in the 2026-11-18 incident above.

## Update 2026-11-29: pricewatch tenant added (not yet verified)

PR #19 (namespace) was merged, then `ghcr-pull` and `pricewatch-db` were
created by hand. This change adds `tenants/pricewatch.yaml`, shaped like
stockstalker's: `pricewatch-deploy:main`, cosign subject = pricewatch's
`images.yml` on `refs/heads/main`, applied by the namespace's `flux` account,
no `postBuild`. Once it is merged, a merge to pricewatch's `main` deploys.

To verify after the merge, in this order:

- `OCIRepository` Ready with `SourceVerified=True`; `Kustomization` Ready.
- Which node `postgres-0` landed on.
- One collection job started by hand: it ends `ok`, and its memory stays within
  the 512 MiB limit. Don't start it close to the scheduled 22:00 UTC run:
  `concurrencyPolicy` doesn't cover manual jobs, so both would collect at once.
- One backup job started by hand lists a dump.

## Update 2026-11-29: pricewatch deployed by Flux, first jobs verified

PR #20 merged 20:24 UTC. Checked read-only, then with one collection job and one
backup job started by hand:

- Source `SourceVerified=True` on `main@sha256:f815ae15…` (pricewatch
  `sha-3f8a1a5`); Kustomization Ready.
- `postgres-0` (PostgreSQL 17.12) landed on wk1, one of the preferred workers.
  One readiness probe failed while it initialised; no restarts. Both PVCs bound.
- `rusta-manual` (on cp1): Job 5 min 38 s including about 1 min before the app
  started. Run `ok`: 5,285 products, 270 requests, no retries. One
  `count_mismatch` warning (a category gave 973 of the 974 it reported).
- Collection memory: highest recorded usage about 101 MiB (working set 94 MiB)
  against the 512 MiB limit, from Prometheus, 17 samples. A short spike between
  samples could be missed.
- `backup-manual`: succeeded in 19 s and wrote a 576 kB dump that passed the
  script's `pg_restore --list` check.
- The `UnexpectedJob` events on both CronJobs come from the two manual jobs.

Not yet seen: the scheduled runs (first collection 22:00 UTC, first dump 00:15
UTC), a dump in the off-site copy, and a restore on the cluster. Failed or
missed Jobs still don't alert.

## Update 2026-12-28: a new GHCR token for every new private app

The token isn't saved when it's created, so it can't be pasted again when a
namespace is added. This replaces the 2026-11-21 idea of reading it from the
password manager CLI; only its expiry date is kept there.

- **Decision:** each new private app gets a newly created classic PAT
  (`read:packages` only), written with `scripts/ghcr-pull.sh`. The script
  already writes to every labelled namespace and `flux-system`, so adding an
  app is also a rotation: the expiry moves forward and the old token can be
  deleted. Still one token for all.
- **Rejected:** copying the secret from an existing namespace. It needs a new
  mode in the script and keeps the old expiry date.

Steps: `clusters/homelab/README.md`, "GHCR token".

## Update 2026-12-28: kustomize-controller lockdown, step 1 of 2

**Finding.** §3 says an app artifact "can't touch other namespaces or
cluster-scoped objects, whatever it contains". That is wrong. Flux's
`flux-edit` ClusterRole is aggregated into the built-in `admin` role, so each
tenant's `flux` account can create a `Kustomization` in its namespace. One
without `serviceAccountName` is applied by kustomize-controller as itself,
`cluster-admin`. A bad artifact could therefore change anything in the cluster.
Checked by SubjectAccessReview for all three tenants (create `Kustomization`:
allowed; patch the Namespace: denied); not tried with a real artifact. No
unexpected `Kustomization` exists: only the three root ones and one per tenant.

**Decision.** Flux's multi-tenancy settings on kustomize-controller, in two
merges so that Flux can't lock itself out:

1. The root Kustomizations (`flux-system`, `infra`, `tenants`) name
   `serviceAccountName: kustomize-controller`, the account they already run as.
   No change in permissions.
2. When those are Ready: `--default-service-account=default` and
   `--no-cross-namespace-refs=true`. A `Kustomization` without an account then
   runs as its namespace's `default`, which has no rights here, and can't use a
   source from another namespace. Nothing uses one today.

**Not on notification-controller:** `--no-cross-namespace-refs` there would
break the `flux-errors` Alert (§5), which lists the tenant namespaces.

## Update 2026-12-28: kustomize-controller lockdown, step 2 of 2

The two flags, as a patch in `flux-system/kustomization.yaml` so that
regenerating `gotk-components.yaml` keeps them. Merge only when step 1 is live:
`flux-system`, `infra` and `tenants` Ready with `serviceAccountName` set.

Check after the merge:

- kustomize-controller has restarted with both flags; all Kustomizations Ready.
- A test `Kustomization` without `serviceAccountName` in a tenant namespace
  fails with a permission error for that namespace's `default` account; delete
  it afterwards.

If the root Kustomizations fail on permissions instead: remove the flags from
the live Deployment with `kubectl edit`, then revert in git.

## Update 2026-12-28: kustomize-controller lockdown live and tested

Step 1 (PR #34) and step 2 (PR #35) merged. The new controller runs with both
flags and reconciled all six Kustomizations without errors. Two temporary
`Kustomization`s in `stegtavling` (`prune: false`, deleted afterwards):

- **No `serviceAccountName`,** the app's own artifact: refused, `User
  "system:serviceaccount:stegtavling:default" cannot patch resource "cronjobs"`.
- **Source in `flux-system`,** with the `flux` account: refused, `cross-namespace
  references have been blocked`.

Neither applied anything, and the app's objects were unchanged. §3's isolation
relies on these flags: keep the patch in `flux-system/kustomization.yaml` when
upgrading Flux, and give every new root Kustomization a `serviceAccountName`.

## Update 2027-01-01: wake-well tenant added (not yet verified)

`wake-well` (public repo) is a sleep and alertness log. It moves here from Azure
Static Web Apps, and is reached only over the tailnet (the rule in ADR-0019).
It follows §3, with these differences from the other tenants:

- **No data in the cluster.** It is static files served by nginx. The log stays
  in each browser, so there is no volume, backup or Secret.
- **Namespace and tenant in one change.** The others needed two because secrets
  had to be created in between. The signed `wake-well-deploy` must be published,
  and both packages public, before this is merged.
- **The app repo is public**, so its Ingress has only the name `wake-well` in
  `tls.hosts` and no rule host. The operator uses the first label as the device
  name and adds the tailnet (`cmd/k8s-operator/ingress.go`).
- **Pod Security `restricted`** and closed network rules, as for the public apps.
  Only the `tailscale` namespace, where the operator's proxies run, reaches the
  app, and the app can't call out. It is the first tailnet app with such rules.

It reserves 16 MiB, with a limit of 64 MiB, plus the operator's proxy pod.

To verify after the merge:

- `OCIRepository` `SourceVerified=True`; `Kustomization` Ready.
- The Ingress got the name `wake-well` without a number at the end. The log is
  tied to the address, so settle this before the log is moved.
- The app opens over HTTPS from a device on the tailnet, and not with Tailscale
  turned off.
- A merge to the app's `main` deploys on its own.

Azure keeps running until the log has been moved.

## Update 2027-01-01: wake-well deployed by Flux

PR #42 merged 05:30 UTC. The app opens on a phone over Tailscale, at
`wake-well.{tailnet}.ts.net` without a number at the end. So Flux accepted the
signature, and the closed network rules let the operator's proxy through.

Not checked: the Flux objects themselves (no cluster access in that session),
that the address stays closed with Tailscale off, and a later merge deploying on
its own. Moving the log and closing the Azure site are separate steps in the
wake-well repo.

## Update 2027-01-01: wake-well keeps its data in the cluster

Replaces "No data in the cluster" above. The sleep log is now saved on the
server, one JSON file per person, and each browser keeps a copy that works
offline (wake-well PR #39).

- **Storage:** a 1 Gi `nfs-client` PVC `logs` (`prune: disabled`), written by a
  small API container beside nginx. Whole files are replaced at once, so there is
  no database and no dump job: the snapshots, the copy on `hgst` and the off-site
  sync of `hdd-mirror/k8s` (ADR-0011) are the backup.
- **Who is asking:** the `Tailscale-User-Login` header that the operator's proxy
  sets, and removes if a client sends it. This relies on the network rule that
  only the `tailscale` namespace reaches the app. Others get in by an invitation
  to the tailnet, or by sharing the device `wake-well` with them.
- **One pod, `Recreate`:** a deploy stops the app for a few seconds.
- It reserves 48 MiB more, with a limit of 192 MiB. No Secret.

Not verified on the cluster yet: that the volume is writable for the API (user
1000), that the header arrives through the operator's proxy, that a file reaches
the off-site copy, and a restore.

## Update 2027-01-01: wake-well's first deploy with data refused, strategy changed

The change above failed in Flux from 21:04 Swedish time, and Discord alerted:
`spec.strategy.rollingUpdate: Forbidden: may not be specified when strategy type
is 'Recreate'`. Nothing was applied, and the version before kept running.

A Deployment created without a strategy gets `rollingUpdate` defaults from the
API server. Server-side apply, which Flux uses, doesn't remove them when `type`
becomes `Recreate`, not even with `rollingUpdate: null`. So **`Recreate` must be
set from the first deploy.** For an existing Deployment, `maxSurge: 0` and
`maxUnavailable: 1` also stop the old pod first. wake-well now uses that, and its
CI upgrades a test cluster from the commit before.

## Update 2027-01-01: wake-well saves its logs on the cluster

The fixed version was published 21:38 Swedish time, and at 21:48 the app on a
phone said that the log was saved on the server under the right Tailscale login.
So the volume is writable for the API, and the header arrives through the
operator's proxy. Left: check that a file reaches the off-site copy, and test a
restore.
