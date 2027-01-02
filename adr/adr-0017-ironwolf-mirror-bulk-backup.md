# ADR-0017: IronWolf 8 TB ZFS Mirror for Bulk Media and Backups; Selective Off-Site

**Status:** Accepted — `tank` created 2026-10-29 (datasets + Sanoid); data not moved in yet
**Date:** 2026-10-28

## Context

- Two used IronWolf 8 TB drives (ST8000VN004, CMR) are installed and
  verified empty (ADR-0009, update 2026-10-28). They replace the planned
  6 TB drives that ADR-0011 named as "the long-term answer" for bulk data.
- The migration upload in the old Azure account was ~1.43 TiB. About
  400 GiB of it (the `tmp` folder) was pulled to `hgst/bulk` on 2026-09-27
  and counted as replaceable (no backup). The other ~1 TiB is still there,
  waiting for room. Its SAS expired 2026-09-28, so the contents can't be
  listed right now.
- `hgst` (one old 1 TB laptop disk) is at 67%: `hgst/bulk` 400G of a 450G
  quota, `hgst/backup` 223G. It has no room for the rest of the migration
  data and no redundancy.
- Off-site (Azure, ADR-0011 §3) is paid per GiB-month. Today it holds only
  `hdd-mirror/k8s` (207 GiB). Off-site copies for all of the bulk data
  cost more than it's worth, so only what can't be replaced should go off-site.

## Decision

### 1. Pool `tank`: a ZFS mirror of the two IronWolfs

```bash
zpool create -o ashift=12 -O compression=lz4 -O atime=off -O xattr=sa \
  tank mirror \
  /dev/disk/by-id/ata-ST8000VN004-3CP101_{ironwolf-serial-1} \
  /dev/disk/by-id/ata-ST8000VN004-2M2101_{ironwolf-serial-2}
```

~7.2 TiB usable. The name is the conventional ZFS pool name from the original Sun docs
(confirmed 2026-10-29); the other pools are named after their disks.
Created only after both extended self-tests show "Completed without error".
No badblocks burn-in (decided 2026-10-29, see ADR-0009).

### 2. Datasets are the off-site boundary

Whether data goes off-site is set per **dataset**, never per folder. It
must be clear from where a file sits whether it has an off-site copy.

| Dataset | Holds | Snapshots | Off-site |
|---|---|---|---|
| `tank/media` | Bulk media that can be re-ripped, re-downloaded or lived without: the migration data by default | Sanoid `media`: daily 7, monthly 3 (covers accidental deletes; cheap, since media rarely changes) | **No** |
| `tank/archive` | Irreplaceable bulk: own photos/video, documents, anything without another source | Sanoid `data` (24/30/6, as `hdd-mirror/k8s`) | **Yes**, own Azure prefix |
| `tank/backup` | Backups of other things (see §4) | Per source | Only if the source has none |

```bash
zfs create -o recordsize=1M tank/media
zfs create -o recordsize=1M tank/archive
zfs create tank/backup
```

`recordsize=1M` suits large sequential media files. Quotas aren't needed
on a 7 TiB pool yet; add them if one dataset starts crowding the others.

**Rule for the migration data:** everything lands in `tank/media`.
Something moves to `tank/archive` only when it's judged irreplaceable.
The default is no off-site copy, and `tank/archive` stays small.

### 3. Moving the data in

1. `hgst/bulk` → `tank/media`: `zfs send` a snapshot, receive into
   `tank/media/…` (or `rsync`; it's 400 GiB of large files). Point the Samba
   `[bulk]` share at `/tank/media`. After checking the copy, destroy
   `hgst/bulk` (ask first, CLAUDE.md rule 5). That frees ~400G on `hgst`.
2. The remaining ~1 TiB from the old migration container: a new short-lived
   **Read + List (+ Delete for pruning)** SAS on `{azure-account}`
   (portal: container → Generate SAS, account key, HTTPS only, 7 days; on
   the host `read -rs u; rclone config update {azure-remote} sas_url "$u"
   >/dev/null`), `rclone copy` into `/tank/media/` on the host (as in
   ADR-0011's update 2026-09-27, as a `systemd-run` unit), **in batches
   within the egress budget of §7**, not in one go. Network time is not the
   limit (~272 Mbit/s → ~100 GB in about an hour).
3. Sort: move the irreplaceable parts to `tank/archive` (`mv` across datasets
   is a copy plus a delete).
4. Once everything is home and checked, delete the old container or account
   (ask first). The data then exists only at home, plus whatever
   `tank/archive` has off-site. Parts already home and on the mirror (the
   400 GiB `tmp`, then each batch) can be deleted from Azure as they land,
   so the storage bill shrinks along the way.

### 4. `tank/backup`

The place for backups that have no home yet. Candidates, each to be decided
when it's set up:

- PC backups from `{workstation}` over SMB (its own share and dataset,
  not `[bulk]`).
- `vzdump` / PBS of the VMs (ADR-0011 §1 left VM-level backups for later).
- Optionally the second local copy of `hdd-mirror/k8s` (today
  `hgst/backup/k8s`). A mirror is a better target than one old laptop disk,
  but the HGST copy works and is a separate pool. Not moved by this ADR.

### 5. Off-site for `tank/archive`

Same mechanism as ADR-0011 §3 (a newest-daily snapshot, `rclone sync` with
`--backup-dir`), in the existing storage account and crypt remote
(`{offsite-crypt-remote}:archive/`). The tier is decided once the size is
known. Cold or Archive are cheaper than Cool for data that's written once
and rarely read, but they have longer minimum retention and read/early-delete
fees, and Archive blobs can't be read or server-side copied without
rehydration (that breaks `--backup-dir`). Not set up until `tank/archive`
has content.

### 6. Monitoring

- Monthly `zpool scrub`: Debian's `zfsutils-linux` cron scrubs all pools
  on the second Sunday at 00:24 (`/etc/cron.d/zfsutils-linux`,
  checked 2026-10-28), so `tank` is included once it exists. zed reports to
  Discord (ADR-0015).
- smartd already covers the disks (`DEVICESCAN`). Scheduled self-tests and
  temperature limits are an open item (ADR-0009).

### 7. Egress budget: optimise for estimated cost (SEK)

Downloading from Azure is billed; uploading isn't. The aim is the lowest
**estimated total cost in SEK** for getting the migration data home.
List prices, Sweden Central, SEK excl. VAT, from the Azure Retail Prices
API (`prices.azure.com`, `currencyCode='SEK'`) on 2026-10-28. The old
migration account's region and tier are **not confirmed yet**:

| SEK | Hot | Cool | Cold | Archive |
|---|---|---|---|---|
| Storage, per GB-month | 0.183 | 0.100 | 0.036 | 0.0099 |
| Retrieval, per GB | 0 | 0.100 | 0.299 | 0.239 + rehydration |
| Minimum retention (early-delete charge) | — | 30 d | 90 d | 180 d |
| Read ops, per 10k | 0.04 | 0.10 | 1.00 | 59.80 |

Internet egress: **first 100 GB per billing period free** (calendar month,
confirmed 2026-10-29; for the whole billing
account, all regions and services), then **0.867 kr/GB**.

**Estimate for the ~1,140 GB not home yet**, with batches of 95 GB/month
(model: egress above the free allowance + storage while each batch waits +
retrieval; minimum retention counted; re-tiering ops ignored, which holds
for few large files):

| Tier the data sits in | All at once | Best plan | How |
|---|---|---|---|
| Hot (as is) | ~906 kr | **~751 kr** | 665 GB paid now, then 95 GB/month for 5 months |
| Cool (as is) | ~1,133 kr | **~733 kr** | 190 GB paid now, then 95 GB/month for 10 months |
| Re-tier to Cold | — | **~586 kr** | 95 GB/month for 12 months, nothing paid |
| Re-tier to Archive | — | **~355 kr** | 95 GB/month for 12 months, nothing paid; rehydrate each batch |

Holding a GB for a later free month pays off while
`months waited × storage price < 0.867 kr`: about 4–5 months on Hot,
8–9 on Cool, ~24 on Cold, ~87 on Archive. That's why the cheap tiers
make the slow plan cheapest.

**Measured 2026-10-28** (Azure Monitor metrics; `az login`, no keys): the
old migration account is in **Sweden Central, LRS, all blobs Hot**:
**3,852,795 blobs, 1,139 GB**. That matches the total minus the 400 GiB
`tmp`, so `tmp` looks already deleted from Azure (to confirm in the rclone
listing). The data includes code and `node_modules`, so files are small
(~300 KB on average). That rules out re-tiering:

| Per-file cost (3.85M files) | Cool | Cold | Archive |
|---|---|---|---|
| Re-tier (write ops) | 384 kr | 691 kr | 461 kr |
| Read back (read ops) | 38 kr | 384 kr | **~23,000 kr** |

Hot read ops for a full download: ~15 kr. Keeping it on Hot costs
**~209 kr/month**, so a slow pull is expensive too:

| Hot: paid now + free months after | Estimate |
|---|---|
| All now (1,044 GB paid) | ~921 kr |
| 759 GB + 3 months | ~778 kr |
| **664 GB + 4 months** | **~765 kr** (cheapest) |
| 474 GB + 6 months | ~792 kr |

The curve is flat around 3–5 months; the real saving is pruning: every
GB not downloaded saves up to 0.87 kr, plus its storage.

**Listing 2026-10-28** (full, decrypted, on the host): 1,134 GB, no file
over 15 GB (so no file breaks the 95 GB batch cap); 3.75M files under 1 MB
hold only 55 GB. Build output and package folders (`node_modules`,
`bin/obj`, NuGet `packages`, `.git`, `dist`…) are 1.61M files / 43 GB;
game libraries 42 GB. Both deleted 2026-10-28/29 (filters kept on the host).
Estimate after that: **~675 kr** (Hot storage now ~193 kr/month).
Folder names stay out of the repo.

**Plan (cheapest estimate, stays Hot):**

1. **One rclone listing with real names** (new Read + List + Delete SAS;
   ~3–4 GB of list responses, inside the month's free allowance). Find
   `node_modules`, build output, code that's already on GitHub, and
   anything else not wanted.
2. **Delete that in Azure** (deletes are free on Hot; millions of small
   files take hours but cost nothing). Ask first.
3. **Pull the rest in one paid batch** of everything except the last
   ~4 × 95 GB, then **95 GB per month** for the remainder (`--max-transfer
   95G --cutoff-mode soft`). Delete each batch from Azure once it's checked
   on `tank`, so storage stops being billed. Recalculate the split after
   pruning (smaller remainder → fewer free months worth waiting for).
4. Delete the container or account when it's empty (ask first).

**Second old account, `{docs-azure-account}`** (found 2026-10-29; Sweden
Central, LRS, not encrypted, 14 containers): **Cool 642 GB / 41,188
blobs, Cold 62 GB / 501, Hot 1.8 GB / 1**. Remote `{docs-azure-remote}:`
with an account SAS (`07-setup-docs-remote.sh`). Reading costs retrieval
on top of egress (Cool 0.0997, Cold 0.299 kr/GB: ~83 kr in total, whenever
it's read). Both accounts share the same free 100 GB/month.

**Joint plan (estimate 2026-10-29, before pruning the second account):**
the free allowance goes to the data that's cheapest to keep waiting.
Cold/Cool wait (0.036/0.10 kr per GB-month) while the Hot container is
mostly pulled and paid for now (0.18 kr per GB-month to wait):

| | Estimate |
|---|---|
| Everything now | ~1,531 kr |
| **~910 GB of the Hot container paid now; second account + rest in free 95 GB/month batches over ~8 months** | **~1,186 kr** (incl. ~83 kr retrieval) |

Storage for both, today: ~259 kr/month.

**Listing of the second account (2026-10-29, list only):** 41,690 files,
706.5 GB.

- **170 GB (36,558 files) are pictures that also exist in the first
  container** (same name + size). They're never downloaded from here:
  once the first container's copies are home, their MD5 is compared with
  the MD5 Azure stores for these blobs (35,437 of 35,442 and 2,115 of 2,138
  have one; reading it is a listing, not a download), and matching blobs
  are deleted here. Files without an MD5 or with a mismatch are pulled.
- **429.5 GB are two large files** (Cool) in the `tmp` container, pulled
  out of Azure into the untracked areas (see "Untracked areas" below).
  The second is pulled **only from leftover free allowance**, in pieces:
  `rclone cat … --offset <current size> --count <free bytes> >> <file>`
  (resumable; the next offset is the file's size), lowest priority after
  the planned batches, and deleted from Azure once complete (~21 kr/month
  on Cool until then).
- The rest (~107 GB) is mostly video recordings (75 GB, 62 GB of it Cold)
  plus small folders.

Revised joint estimate: **~1,044 kr** pulling the two large files,
**~740 kr** without them (no tier changes. Moving large files to Archive
and 1–100 MB files to Cool/Cold was estimated at ~409–688 kr over 11–16
months, 2026-10-29; not decided yet).

Other rules:

- Other downloads count against the same 100 GB: off-site restore tests
  (ADR-0011 §3), `rclone check`/`cryptcheck` (they read the data). Keep a
  5 GB margin. Uploads and the nightly off-site sync have no transfer cost
  (operations only).
- The 400 GiB pulled 2026-09-27 (ADR-0011) went ~330 GB past the free
  allowance: roughly 290 kr at today's list price.

**Tracking:** every batch gets a row in the log below (date, GB
downloaded that month from all sources, cumulative, what's left). Before a
batch, check the month's earlier rows and the **billed meter** (Cost
Management, group by Meter, "Standard Data Transfer Out"; the 100 GB free
allowance applies to it). Don't use Azure Monitor `Egress` for the budget:
it also counts traffic inside Azure. Rows are added in this ADR, no new
Update section per batch.

**Why the off-site account showed ~1 GB/day (found 2026-12-07).** The nightly
sync uploads the one file that changes (0.7–1.1 GiB) and, because of
`--backup-dir`, first copies yesterday's version server-side into the
deleted-files area. Monitor counts that read as egress (~90% of the night's
upload, only in the sync's hour). It isn't a download to the host, and the
billed meter is lower, consistent with it not being counted: November
billed 87.2 GB against 105.6 GB in Monitor. Nothing to change in the sync. Query used: Cost Management API,
`ActualCost`, grouped by `MeterSubCategory` and `Meter` (rate-limited;
retry with backoff).

| Month | Batch | GB from Azure this month | Migration data home (cumulative) | Not home yet |
|---|---|---|---|---|
| 2026-09 | `tmp` (ADR-0011) | ~430 | ~430 GB (400 GiB) | ~1.1 TB |
| 2026-10 | partial `az storage blob list` (stopped), metrics | <1 (list responses) | ~430 GB | 1,139 GB, 3.85M files |
| 2026-10 | full decrypted listing (`rclone lsf -R --fast-list`, kept on the host); **deleted** game libraries (7,127 files, 42 GB) | ~4 (list responses) | ~430 GB | 1,092 GB, 3.85M files |
| 2026-10 | listing of `{docs-azure-account}` (+ MD5 metadata for two folders) | <0.1 | — | — |
| 2026-10 | dry run + **deleted** build output and package caches (1,517,218 files, 39.3 GB; `packages/` only next to a `.sln`/`.csproj`) | ~8 (two listings) | ~430 GB | 1,052 GB, 2.33M files |
| 2026-10 | first large file from the second account (Cool, 215 GB; pulled, then deleted from Azure). **October total ~234 GB** (~19 GB before it, Azure Monitor `Egress`): ~134 GB billed, est. ~137 kr incl. Cool retrieval | ~215 | — | second account: 1 large file (215 GB) + ~107 GB + 170 GB duplicates |
| 2026-11 | second large file, first piece (`rclone cat --offset 0 --count 85000000000`, 85.0 GB of 214.7 GB; Cool). ~6.2 GB before it (Azure Monitor `Egress`, 1–8 Nov). **November total so far ~91 GB**: nothing billed, est. ~8.5 kr Cool retrieval | ~91 | — | second account: 129.7 GB of the large file + ~107 GB + 170 GB duplicates |
| 2026-11 | final: nothing more pulled after 8 Nov. **Billed meter (Cost Management, "Standard Data Transfer Out"): 87.2 GB, SEK 0.** Azure Monitor `Egress` said ~105.6 GB, but it also counts the off-site backup's copies inside Azure (see note below) | ~87 | — | unchanged |
| 2026-12 | first batch from the old Hot container (`rclone copy … --max-transfer 80G --cutoff-mode soft`, 9,052 files, 93.2 GB, 2 h 13 min) into `tank/media`; sizes, names and empty files checked, then **deleted from Azure** (9,052 files, list from the log, no listing). **Billed meter 88.5 GB by 7 Dec** (Monitor: 93.2 GB migration account + 4.0 GB off-site account; reporting lags, unit not confirmed) | ~97 | ~523 GB | 958.8 GB, ~2.32M files; second account unchanged |
| 2027-01 | files from both accounts, 1–2 January (~622 GB, mostly billed; est. ~465 kr egress + retrieval, to confirm on the billed meter). Checked, then deleted from the Hot container; the second account's copies stay for now. December's final billed meter: 95.4 GB, SEK 0 | ~622 | ~1,013 GB | Hot container: ~397 GB (all that's stored there); second account: ~277 GB stored, ~95 GB of it not home |

**Lessons from the first Hot batch (2026-12-04).** rclone's `G` is GiB:
`--max-transfer 80G` is 85.9 GB, and a soft cutoff lets files in flight
finish, so it ended at 93.2 GB. Use ~75G to land near 85 GB. Don't run
`rclone check` or a full listing to verify a batch: listing 2.3M files costs
a few GB of egress. Verify from the copy log instead (names against disk, no
partial files, empty files re-checked at the source with `--files-from-raw`)
and delete the batch with `rclone delete --files-from-raw` built from the
same log. Priority this month went to the Hot container; the large file in
the second account stays at 85.0 of 214.7 GB (Cool, ~13 kr/month) until a
later month has allowance left.

## Update 2026-10-29: `tank` created

- Both extended self-tests "Completed without error" (ADR-0009); drives
  re-checked empty (no signatures, partitions or ZFS labels) just before.
- `zpool create` as in §1 (by-id, `ashift=12`): mirror-0 ONLINE, 7.14T
  available. Datasets as in §2: `tank/media` and `tank/archive`
  (`recordsize=1M`), `tank/backup` (128K).
- Sanoid (`/etc/sanoid/sanoid.conf`, backup `sanoid.conf.bak-2026-10-29`):
  `[tank/media]` → new `template_media` (daily 7, monthly 3, no hourly),
  `[tank/archive]` → `template_data` (24/30/6). Checked with
  `sanoid --take-snapshots --readonly --verbose`.
- Monthly scrub and zed alerts cover `tank` with no change (§6).
- **`tank/nosnap`** (`recordsize=1M`, `com.sun:auto-snapshot=false`) added
  for data that should never be snapshotted: replaceable or churning
  files where snapshots would only hold on to deleted or overwritten
  blocks. Not in `sanoid.conf`, no off-site. Sanoid entries here aren't
  recursive, so children of `tank/media` or `tank/archive` would also go
  unsnapshotted: create new datasets as siblings, or add them explicitly.
- **Samba share `[nosnap]`** → `/tank/nosnap`, same settings as `[bulk]`
  (ADR-0011 §4: `valid users = {user}`, SMB3, LAN + tailnet only;
  `smb.conf.bak-2026-10-29` on the host). Directory owned by `{user}`.
- **`hgst/bulk` and its `[bulk]` share stay for now** (decided
  2026-10-29); the ADR-0011 plan to move bulk media to `tank/media` and
  destroy `hgst/bulk` is on hold.
- **Untracked areas** (decided 2026-10-29): what's stored in `scratch`,
  `hgst/bulk` and `tank/nosnap` is not recorded in this repo. Only the
  areas themselves (pools, datasets, shares) and Azure egress for
  anything pulled into them are.

## Alternatives considered

- **mdadm or btrfs mirror.** Rejected: everything else on the host is ZFS
  (sanoid/syncoid, zed, scrub, `zfs send`), and ZFS checksums detect bit
  rot on media that's read rarely.
- **Off-site for all bulk data.** Rejected on cost: ~1.4 TiB plus growth,
  for data that's mostly replaceable.
- **Per-folder include/exclude lists for the off-site sync.** Rejected:
  easy to get wrong silently. A dataset boundary is visible in the path and
  in `zfs list`.
- **Keep `bulk` on `hgst` and use `tank` only for new data.** Rejected:
  `hgst` is full and has no redundancy; the migration data belongs on the
  mirror.

## Consequences

- `tank/media` has no off-site copy. Losing the server (fire, theft) loses
  it. Accepted: it's replaceable by definition. `tank/archive` is what's
  protected, so the sorting in §3.3 matters.
- After the migration data is home and the old container is deleted,
  anything that wasn't moved to `tank/archive` has a single copy (the
  mirror plus snapshots).
- Two used, out-of-warranty drives with different ages (2021, 2023) in one
  mirror. Different batches lower the risk of both failing together. A
  failed drive is replaced at own cost.
- `hgst` keeps only `hgst/backup` after `bulk` moves (~223G of 928G). Its
  free space has no role yet.
- Off-site cost grows only with `tank/archive`.

## Open items

- ~~Create `tank` and the datasets after the self-tests (no burn-in).~~ Done
  2026-10-29 (see Update).
- Move `hgst/bulk` → `tank/media`, repoint Samba, then destroy `hgst/bulk`
  (ask first).
- ~~Confirm the old migration account's region and tier.~~ Done
  2026-10-28: Sweden Central, LRS, Hot, 3.85M blobs, 1,139 GB.
- Check this month's egress in the Azure cost view.
- Confirm `tmp` is gone from the old container (metrics suggest so).
- New Read + List + Delete SAS; rclone listing; prune in Azure (ask
  first); recalculate the split; pull (paid batch + ~4 free months, §7),
  logging each batch. The container stays Hot.
- Sort irreplaceable data into `tank/archive`; then choose the Azure tier and
  extend the off-site sync to `archive/`.
- Delete the old migration container or account once everything is home
  (ask first).
- Decide which backups go to `tank/backup` (PC, vzdump/PBS, k8s replica).

## Update 2026-12-09: `[media]` share

- **Samba share `[media]`** → `/tank/media`, same settings as `[nosnap]`
  (`smb.conf.bak-2026-12-09` on the host). It's the place for files that
  should be mirrored and snapshotted but have no off-site copy.
- The dataset's existing files were owned by `root` (copied in on the host),
  so `/tank/media` was `chown -R`'d to the share user. Write access checked
  on the host as that user.
- Later copies into `tank/media` run as `root` (§3 batches) need the same
  `chown`, or the files are read-only over the share.
- `[bulk]` still points at `/hgst/bulk` (single disk, no redundancy).

## Update 2027-01-02: January batches, split re-estimated

- The user chose to pay for a larger January batch instead of waiting for
  free months. January's free allowance is used up: further downloads this
  month are billed.
- **Re-estimate before the batches** (list prices 2027-01-01, SEK excl. VAT:
  egress 0.8904/GB above 100 GB, Hot 0.1883, Cool 0.1024, Cold 0.0368 per
  GB-month; 95 GB free per month; both old accounts):

  | Plan | Paid download | Estimate |
  |---|---|---|
  | Everything now | 1,104 GB | ~1,020 kr |
  | 4 months | 820 GB | ~835 kr |
  | **6 months** | **~630 GB** | **~800 kr** |
  | 8 months | 530 GB | ~810 kr |
  | Free allowance only, 13 months | 0 | ~1,240 kr |

- Files keep their original paths and are sorted later. What's irreplaceable
  then moves to `tank/archive`.
- **Off-site:** files deleted from the Hot container don't wait for an
  off-site copy (decided by the user). Until `tank/archive` has one, they
  exist only on `tank`, except those also in the second account. The second
  account's copies stay until then; this replaces "matching blobs are
  deleted here" in §7.
- **Finding duplicates:** the Hot container is rclone crypt, so Azure's
  checksums are of the encrypted data and can't be compared with home
  copies. Name + size alone isn't enough: some matches differed in content.
  Compare the first and last 64 KiB through a read-only `rclone mount` with
  64K read chunks (little egress). In the second account, compare the stored
  MD5 with the home copy before deleting; the few files without one must be
  downloaded, from spare free allowance.
- Delete by exact file list only, after re-checking the home copies.
