# ADR-0019: Public Apps through Cloudflare Tunnel, One Tunnel per App

**Status:** Accepted 2026-12-27 — **`stegtavling` deployed 2026-12-27** (first public app)
**Date:** 2026-12-27

## Context

`stegtavling` (private repo) is a step competition app for family and
friends. They must reach it over public HTTPS without joining the tailnet.
Until now everything in the cluster has been tailnet-only (ADR-0010,
ADR-0013) and nothing is open inbound (ADR-0018).

## Decision

- **Cloudflare Tunnel with an own domain** (decided 2026-12-27).
  `cloudflared` connects outbound, so no port is opened in the router and the
  home IP isn't published. Cloudflare terminates TLS and can see the traffic.
- **One tunnel per app, in the app's namespace.** `cloudflared` is part of the
  app's own `deploy/k8s/`, like an Ingress would be (ADR-0018 §3). A leaked
  token or a mistake affects one app, and removing the app removes its way in.
- **The route is configured in Cloudflare**, not in git. The public hostname
  is a site value (ADR-0014) and stays out of this repo.
- **The tunnel token is a Secret** created by hand (`cloudflare-tunnel`, key
  `token`), as in ADR-0018 §4.
- **NetworkPolicies limit the tunnel.** With routes managed in Cloudflare,
  whoever controls that account could otherwise point a hostname at anything
  on the LAN. `cloudflared` may only reach the app's pod, cluster DNS and
  public addresses on ports 7844 and 443. The app only accepts traffic from
  `cloudflared` and has no egress.
- **Everything else stays tailnet-only.** A new public app needs an Update here.

`stegtavling` is the third Flux tenant and follows ADR-0018: SQLite on
`local-path-retain`, one instance, and a nightly copy at 00:30 UTC to an
`nfs-client` PVC, before the 01:30 UTC snapshot (ADR-0011). It requests
about 110 MiB in total, with limits of 64 (nginx), 192 (API) and 128 MiB
(`cloudflared`).

## Alternatives considered

- **Tailscale Funnel:** already have the operator, but it only serves
  `*.ts.net` names, which would publish the tailnet name.
- **Port forward + ingress controller + Let's Encrypt:** opens the home
  network inbound and publishes the home IP.
- **One shared `cloudflared` for all apps:** saves some memory per app, but
  needs network access to every public app's namespace.

## Rollout

1. This change: Namespace (labelled `homelab/ghcr-pull=true`), `flux` service
   account and RoleBinding, `flux-errors` Alert.
2. By hand: `scripts/ghcr-pull.sh`, then the tunnel and its Secret
   (`deploy/README.md` in the stegtavling repo).
3. A second PR: `tenants/stegtavling.yaml`, once the app's `main` has published
   its artifact.

## Verification (after rollout)

- `OCIRepository` `SourceVerified=True`; `Kustomization` Ready.
- The app loads on the public hostname from outside the home network.
- From a pod labelled `app=cloudflared` in the namespace, a LAN address is not
  reachable (the policies have not been tested on this cluster).
- One backup job started by hand writes a copy.

## Update 2026-12-27: stegtavling tenant added (not yet verified)

The namespace was merged (PR #29) and the app's `main` published its signed
artifact `stegtavling-deploy` (`sha-5ff8f48`). This change adds
`tenants/stegtavling.yaml`, shaped like pricewatch's: cosign subject =
stegtavling's `images.yml` on `refs/heads/main`. Merge it only when
`ghcr-pull` and `cloudflare-tunnel` exist in the namespace; until then the
source or `cloudflared` fails and alerts. Then run the verification above.

## Update 2026-12-27: stegtavling deployed and verified

PR #30 merged 22:33 UTC. Checked on the cluster and from outside:

- `OCIRepository` and `Kustomization` Ready; `stegtavling` 2/2 and `cloudflared`
  1/1. Later merges to the app's `main` deployed on their own.
- The app loads on its public hostname over HTTPS.
- NetworkPolicies work on this cluster: a pod labelled `app=cloudflared` reached
  the app but not the Proxmox host (192.168.1.10:8006).
- A backup job started by hand wrote a copy.

**Cloudflare cached the app.** The zone's settings replaced the app's
`Cache-Control: no-cache` with `max-age=432000` and cached the HTML too, so new
versions didn't show. Fixed with a Cache Rule (Bypass cache) for the hostname.
It must be last in the list, or another rule overrides it. The next public app in
the zone needs the same: check for `cf-cache-status: DYNAMIC` on the page.

Not yet seen: the scheduled backup (00:30 UTC), a copy in the off-site backup,
and a restore.

## Update 2026-12-28: Pod Security `restricted` on the public app's namespace

From a security review of the public app. The app's artifact
is applied with `admin` in its namespace, so a bad artifact could create a
privileged pod and reach the node. The `stegtavling` namespace now has
`pod-security.kubernetes.io/enforce: restricted`. The next public app should
have the same label.

**The label depends on the kustomize-controller lockdown** (ADR-0018 Update
2026-12-28). The `flux` service account can't change namespace labels itself,
but its `admin` role lets it create a Flux `Kustomization` in the namespace.
Before the lockdown, one without `serviceAccountName` was applied as
`cluster-admin`, which could lift the label or create a privileged pod in
another namespace. Since the lockdown went live the same day it runs as the
namespace's `default` account; a test one in `stegtavling` was refused. Don't
remove those controller flags.

- The app, `cloudflared` and backup pods pass the `restricted` checks (evaluated
  with the Kubernetes policy library; a server-side dry run of the label on the
  cluster gave no warnings for the existing pods). Running pods aren't affected
  by the label; it applies when a pod is created.
- The restore pod in the app's `deploy/README.md` failed them and is updated in
  a separate PR there. Merge that one first.
- Check after merge: start a backup job by hand and see that it completes.

## Update 2026-12-28: `restricted` live, backup verified

The label is live on `stegtavling`. A privileged test pod (server-side dry run)
was refused by `restricted:latest`. A backup job started by hand completed in
5 s and wrote its file. The first scheduled backup (00:30 UTC, before the label)
also completed.

Left: a copy in the off-site backup, and a restore.

## Update 2027-01-01: storage-manager as the next public app, namespace first

Storage Manager moves here from Supabase and Azure. It follows the same pattern
as stegtavling: its own tunnel, `restricted` namespace, default-deny network, and
a tenant that follows the signed `storage-manager-deploy`. Differences:

- The app repo is public, so its images and artifact are too. No `ghcr-pull`.
- PostgreSQL 17 on `local-path-retain`, with a dump at 00:15 UTC to `nfs-client`
  (14 days kept). Images are on `nfs-client` only.
- The app may reach the internet on port 443, for sign-in with Google and
  Facebook, but not the home network.

This change adds the namespace, the `flux` account and the alerts. Then, in order:
secrets by hand (`deploy/create-secrets.sh` in the app repo), a Cache Rule
(Bypass) for the hostname, and a second PR with `tenants/storage-manager.yaml`.

## Update 2027-01-01: storage-manager runs, and gets a test environment

`storage-manager` was deployed by Flux on 2027-01-01 and is public on a test
hostname. Real sign-in, a copy of the data, a backup and a restore were tried there.

It will become the live app, so the test hostname moves to a second namespace,
`storage-manager-test`, which stays after the switch:

- **Separate:** its own database, images, secrets and tunnel. The network rules
  of each namespace only allow its own pods, so neither reaches the other.
- **Same artifact, different tag:** the test environment follows `main`. The live
  one follows `live`, which the app repo's `release.yml` moves to a version that
  is already signed. The signature is on the digest, so the same check applies.
- **No nightly backup** in the test environment.
- **Memory:** at most about 1.3 GiB more if everything reaches its limit, and about
  300 MiB in requests. Check `kubectl top nodes` before adding it.

This change adds the namespace, the `flux` account and the alerts. The tenants come
in a second PR, once the secrets exist and a first version is released.
