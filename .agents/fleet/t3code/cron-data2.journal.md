# Cron Data 2 installation journal

## 2026-12-04: OpenZFS 2.4.4 module and tools, first reboot

- Why: actacollecta#24745. srcpool wrote zero-filled files through the 2.4.0/2.4.1 dedup race openzfs/zfs#18366, fixed in 2.4.4 ("zio_ddt_write: compute have_dvas after taking dde_io_lock").
  - Nei chose this option (a) in Slack.
  - 2.4.5 came out 2026-12-03 with more DDT fixes and the `zfs_prune` batching fix #19266, which targets the old `arc_prune` CPU burn. It was not taken because it was one day old.
- Module: `apt install dkms` was the only package change.
  - Signed upstream tarball (Tony Hutter's key; sha256 `2a3c70d5...c8b1`) in `/usr/src/zfs-2.4.4`, made with `scripts/dkms.mkconf`, then `dkms add/build/install` for 7.0.0-1018-aws (booted) and 7.0.0-1014-aws (fallback).
  - Modules go to `updates/dkms`, which overrides the in-kernel 2.4.1.
- Tools: `/opt/zfs/2.4.4` was built with the 2.4.1 recipe, changing only the version and paths.
  - The build reused the private dependencies in `/var/tmp/cron-data2-zfs-trial-20261025/tooling/dependencies/`.
  - Build tree: `/var/tmp/zfs-build-20261204/tooling/`. Configure found the same libraries and the layout is the same, except that upstream dropped `etc/sudoers.d`.
- Guard: `configure-startup.sh` no longer hardcodes 2.4.1. It requires the tools' X.Y.Z to equal the module's, and it checks `<prefix>/sbin/{zfs,zpool}` as root-trusted.
  - The storage unit has `TOOLS_DIR=/opt/zfs/2.4.4/bin`, and `storage-telemetry.sh` has the 2.4.4 `PATH`.
  - The `.bak.20261204T043002Z.*` files beside each file are the backups. Copies and run snapshots: `/var/tmp/zfs-upgrade-20261204/`.
  - Before installing, the edited guard was tested in `check` mode: it passed with the 2.4.1 tools and refused the 2.4.4 tools against the 2.4.1 module.
- Reboot at 04:30 UTC, with zero active runs on all four T3 servers; the host was back at 04:34.
  - The guard imported the pool, which was not exported, and mounted all three datasets. `zfs version` gives 2.4.4-1 for both the tools and the kmod.
  - The ARC parameters were applied. All four `t3code` services, nginx and docker were up, and no units failed. No stale git locks.
  - A manual `src-update` succeeded.
- After the reboot, Rich's rootless Docker had 66 containers (17 compose projects) stopped with `Exited (255)`. They have no restart policy, so they were left for him.
  - List: `/var/tmp/zfs-upgrade-20261204/rich-containers-after-reboot.tsv`.
- Not done: the scan of srcpool for files that were zeroed before the upgrade. The fix prevents new zeroed files only.

## 2026-11-30: System services favoured for CPU

- `systemctl set-property system.slice CPUWeight=200` (default 100): on a core that both want, system units get 2/3 and all users together 1/3. VM-wide, so it covers every account. Applied live, no restarts. Drop-in: `/etc/systemd/system.control/system.slice.d/50-CPUWeight.conf`. Undo: `CPUWeight=`.
- Before: 32 cores, load about 8, CPU pressure near 0. The largest system unit, `cron.service`, used 87k CPU-s in 21 days, so the weight gives batch work little.
- Same setting as cron-data3 on the same day; no core pinning here.

## 2026-11-29: Hourly maintenance for the shared git stores

- At Nei's request, applied the cron-data3 git store setup to all three stores under `/src/bare`: `QuorumUS/actacollecta` (1,181 worktrees), `QuorumUS/quorum-site` and `pingdotgg/t3code`. All are owned by `t3-questor`.
- Before: default automatic gc. It ran (actacollecta's last on 2026-11-27), but it is a full gc over every worktree, started at random by agent commits. The t3code store had 165 packs because automatic gc had not merged them (cause not found). No stale locks and no corrupt loose objects.
- Snapshot `srcpool/src@pre-git-tuning-20261129` (ZFS tools in `/opt/zfs/2.4.1/bin`). Last-resort only: rolling back discards every commit and ref written since in `/src`. Destroy it after a few days.
- Each store: `gc.auto=0`, `maintenance.auto=false`, `gc.worktreePruneExpire=never`, `core.untrackedCache=true`. Revert any of them with `git config --unset`.
- Template system units `git-store-maintenance@.{service,timer}`. The instance is the escaped store path (`systemd-escape --path /src/bare/QuorumUS/actacollecta`). They run hourly, as `t3-questor:src`, `UMask=0002`, `Nice=19`, idle I/O, 50 min timeout, and run only `pack-refs`, `loose-objects`, `incremental-repack` and `commit-graph`. Before each run, they delete a `maintenance.lock` older than 2 h and temp object files older than 1 day. Add a store with `systemctl enable --now git-store-maintenance@$(systemd-escape --path <store>).timer`. Logs: `journalctl -u 'git-store-maintenance@*'`.
- After two runs (1-5 s each): loose objects near 0; packs actacollecta 23 to 6, quorum-site 60 to 27, t3code 165 to 133 (it drops further each run). actacollecta `show-ref --head` 0.04 s.
- Never run on these stores: `git gc` in any form, `git maintenance run` without `--task=`, `git maintenance start`, or a plain `git worktree prune`.

## 2026-12-05: update-src forces read-only reference checkouts

- Installed the shared `update-src` from super-system-stuff: it forces each read-only reference checkout to its target instead of skipping one that `git status` calls dirty; untracked and ignored files stay.
  It keeps this host's ZFS zero-object stopgap (QuorumUS/actacollecta#24745), now in the shared copy too.
  Old copy: `/usr/local/bin/update-src.bak.20261205`. Reached from cron-data3 as root (`/root/.ssh/cron-mesh.conf`).
- Installed super-system-stuff `130962c`: `writable_tree` opens a tracked `__pycache__` the maintainer owns. `src-update.service` passed after it.
