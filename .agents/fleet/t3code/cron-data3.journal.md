# Cron Data 3 installation journal

## 2026-12-01: Root IOPS kept at 12,000

- Scheduled check: lower the root volume to 3,000 IOPS if 24 h without swap show it does not need more (rule: p99 under 2,400 IOPS, no long stretch near 3,000).
- AWS SSO and Teleport had expired, so no CloudWatch 1-minute data. Used `sar -d` (10-minute averages) for `nvme0n1` from 2026-11-30 20:10 to 2026-12-01 20:30 UTC: 147 samples, median 308, p95 1,395, max 2,604 tps. Over 2,400 at 02:40, 03:20 and 07:50 UTC; 03:20-03:30 also had 85-93% util with about 12 MB/s reads.
- Ten-minute averages of 2,600 mean one-minute peaks above that, so 3,000 would cap the disk again. Not changed. A middle value such as 6,000 would fit the peaks; it needs Nei's OK.

## 2026-11-30: Swap moved off the root EBS

- Goal (Nei): no swap on the root volume; a small dedicated swap volume with 12,000 IOPS ("I'd rather things stayed in RAM").
- New volume `vol-06e91139b9a30a714` (`Name=cron-data3-swap`): gp3, 24 GiB (the minimum size for 12,000 IOPS at 500 IOPS/GiB), 125 MB/s, encrypted with the same KMS key as root. Created and attached as `/dev/sdg` (`nvme2n1`) from `AnsibleTowerMinionProd`. It is not delete-on-termination.
- `mkswap -L cron-data3-swap`, fstab line by UUID with `sw,pri=10,nofail` (backup `/var/tmp/fstab.bak-20261130-swapvol`), `swapon -a`.
- `swapoff /swapfile` as unit `swapoff-swapfile-20261130` (8.5 min, 6.9 GiB moved), fstab line commented out, file deleted. Root has no swap files now.
- After: load 38, IO "full" 6-8%, root disk about 1.8k IOPS (47% util), swap disk about 0.6k IOPS, 3.7 GiB of 24 GiB swap used.

## 2026-11-30: Swap storm from billtext tests; ARC and swap resized

- Symptom: load about 232 on 48 cores; IO and memory pressure "full" about 84%; CPU pressure 0. The ZFS pool disk (`nvme1n1`) was 16% busy. The root EBS (`nvme0n1`, holds the swap files) was at its 12,000 IOPS limit: 7.1k reads and 4.9k writes/s of about 4 KiB, 93% util, queue 56.
- Cause: 74 `billtext_cleanup` pytest processes from Quentin threads (about 1-2 GiB each, many in rootless Docker; 36 had run 6-24 h) held 44.6 GiB of swap and 24 GiB RSS. Anon memory was only about 28 GiB of 185; the ARC (49 GiB, `c_max` 72 GiB) and the tests pushed the kernel to swap. 71 of 74 runs sat in D state.
- At Nei's request:
  - SIGKILL (exit 137, the OOM killer's signal) to the 35 Quentin pytest processes older than 6 h. List: `/var/tmp/quentin-stuck-pytest-20261130.{pids,txt}`.
  - Messaged the 29 Quentin threads that ran these tests: run only targeted tests, one process, no `-n`, no background runs. Sent with pensaplexa's T3 client and a 15-min token, revoked after. Files: `/var/tmp/billtext-notice/`.
  - `zfs_arc_max` 72 GiB to **48 GiB**, live and in `/etc/modprobe.d/90-cron-data3-zfs-20261101.conf` (backup in `/var/tmp`). 24 GiB was tried first and rejected: the ARC could not shrink below its pinned metadata (dnodes 17.4 GiB, data only 0.5 GiB), misses doubled and `arc_prune` used 1.35 cores. At 48 GiB `arc_prune` runs about 16/s.
  - Swap 64 GiB to 16 GiB: `swapoff /swapfile2`, deleted it, commented it out in `/etc/fstab` (backup `/var/tmp/fstab.bak-20261130`). `vm.swappiness` 60 to 10 in `/etc/sysctl.d/90-cron-data3-swappiness.conf`.
- After 20 min: load 88, IO "full" 7%, memory "full" under 1%, root disk about 2.5k IOPS, 101 GiB available.
- Open: Quentin's slice has no memory limit, and nothing stops dozens of parallel billtext suites. The messages are guidance, not a limit.

## 2026-11-30: CPU headroom for the system

- Goal (Nei): Quentin's load must never take all CPU time from kernel threads, ssh, teleport and maintenance.
- Before: no CPU cgroup limits; every slice at weight 100. `user-987.slice` (t3-quentin) used about 90% of all user CPU time since boot. CPU pressure was low (some 1-2%); the load of about 170 was disk and memory waits.
- `systemctl set-property user-987.slice AllowedCPUs=0-45`: Quentin and everything it starts (T3, agents, rootless Docker, timers) run only on cores 0-45. Cores 46-47 stay free for everything else. Only Quentin is pinned, at Nei's request. Undo: `AllowedCPUs=`.
- `systemctl set-property system.slice CPUWeight=200`: on a core that both want, system units get 2/3 and `user.slice` 1/3. Not 1000, because `cron.service` is the largest CPU user in `system.slice` (about 719k CPU-s in 33 days) and would get most of Quentin's share. Undo: `CPUWeight=`.
- Both persist through drop-ins in `/etc/systemd/system.control/{user-987,system}.slice.d/`. Applied live; no T3 restart.
- Quentin keeps root sudo, so work it starts as a system unit is outside the pin. Python's `os.cpu_count()` still reports 48.

## 2026-11-29: Shared actacollecta git store maintenance

- A stale `objects/maintenance.lock` (empty, from 2026-11-04) had stopped all automatic git maintenance in `/src/bare/QuorumUS/actacollecta`. Before: 357k loose objects (8.1 GiB), 163 packs, 78k loose refs, `show-ref --head` 1.6 s, `worktree list` 5.3 s (load about 215).
- At Nei's request, followed the rollout in `docs/git-worktrees-at-scale/README.md` (uncommitted, research worktree `research-worktree-stora-785ad2ff80c238c3`):
  - Snapshot `srcpool/src@pre-git-tuning-20261129` (ZFS tools are in `/opt/zfs/2.4.1/bin`, not on `PATH`). Last-resort only: rolling back discards every commit and ref written since, in every repository under `/src`. Destroy it after a few days; it pins the replaced packs.
  - Store config: `gc.auto=0`, `maintenance.auto=false`, `gc.worktreePruneExpire=never`, `core.untrackedCache=true`. Revert any of them with `git config --unset`. Keep the first two: a full `git gc` at this worktree count runs out of memory.
  - Removed the stale lock, a stale ref lock (`refs/heads/t3/710af1b6.lock`, 2026-11-17), and 13 worktree `index.lock` files from 2026-11-04 to 2026-11-25. All were empty, and no process held them or used their worktrees.
  - `pack-refs --all`: 13 s, 78k loose refs to 6.
  - `maintenance run --task=loose-objects` failed on a corrupt loose object, `8a03f707dd9f38d71ba90c212cba17457d803245`: 165 zero bytes, written by `t3-quentin` on 2026-11-27 01:17 UTC. It was the only non-zlib file among 205k loose objects. No pack, ref or commit written at that time contains it. Moved to `/var/tmp/git-corrupt-20261129/`.
  - Then six passes (about 80 s each, up to 2.3 GB RSS) and `incremental-repack` with `commit-graph` (17 s). Loose objects 357k to 7, packs 163 to 154, multi-pack-index and commit-graph rewritten. Disk: packs 3.0 GB plus 8.1 GiB loose became 10.1 GB of packs.
- After (load about 58): `show-ref --head` 0.08 s, `worktree list` 0.31 s, `fetch --dry-run` 1.5 s. `log --walk-reflogs --all` stayed at 39 s; packing does not help it, because the cost is the reflogs.
- Added system units `actacollecta-git-maintenance.{service,timer}`: hourly, as `t3-cardoso-neto:src`, `UMask=0002`, `Nice=19`, idle I/O, 50 min timeout. They run only `pack-refs`, `loose-objects`, `incremental-repack` and `commit-graph`. Before each run, they delete a `maintenance.lock` older than 2 h and `tmp_obj_*`/`tmp_pack_*`/`tmp_idx_*` files older than 1 day, and log what they delete. Logs: `journalctl -u actacollecta-git-maintenance.service`. Disable with `systemctl disable --now actacollecta-git-maintenance.timer`.
- Never run on this store: `git gc` in any form, `git maintenance run` without `--task=` (its default task is gc), `git maintenance start`, or a plain `git worktree prune`.

## 2026-11-29: Root disk full, Quentin's Docker pruned

- Root (`/dev/nvme0n1p1`) was at 100% with 4.4 GiB free. The Datadog alert is still muted, so nobody was told.
- The cause was Quentin's rootless Docker. It builds a new 2.5 GB `billtext-cleanup:q<issue>` image for nearly every task and never removes them. Before the cleanup: 106 images (194 GB), 111 GB of build cache, 139 volumes (24 GB).
- At Nei's request, as `t3-quentin`: removed build cache older than 24 hours, stopped containers older than 7 days, all volumes that no container used (22.9 GB), images that no container used and that were older than 48 hours, then all build cache (99.3 GB). Running containers and their images were not touched.
- At Nei's request, deleted `/var/tmp/backlog-10243-dates` (36 GiB), `virgil-consolidation-20261006` (12 GiB) and `cron3-canonical-migration-20261026` (8.9 GiB). Nothing in them had changed for 14 days, and no process had files open in them.
- Result: 228 GiB free (78% used).
- `t3-cardoso-neto`'s rootless Docker daemon was running but did not answer `docker system df` (it timed out after 60 s). It was not restarted. It held about 112 GiB on 2026-11-21.
- Other sizes measured: `/tmp` 48G, `/webapps` 51G, `/var/lib/t3code/cardoso-neto` 91G without Docker, `/var/lib/t3code/quasar` 18G, `/var/log` 5.9G. A full `du` of `/` did not finish in 30 minutes.
- About 3 hours later, Quentin's Docker had grown back: images went from 58 to 104 GB and build cache from 2.6 to 79 GB, about 25 GB an hour. `billtext_cleanup/Dockerfile` copies `src` before `uv sync`, so any source change rebuilds the 1.31 GB dependency layer.
- At Nei's request, added `docker-prune.timer` (hourly) and `docker-prune.service` as user units in `t3-quentin`. The first rules (images older than 12 h, build cache above 20 GB) freed 65 GiB: 221 GiB free.
- Nei asked to keep the cache that builds reuse, so dependencies are not downloaded again. The service now runs `~t3-quentin/.local/bin/docker-prune`:
  - Always: stopped containers older than 7 days, anonymous volumes, images that no container uses and that are older than 7 days, and build cache not used for 7 days. `buildx prune --filter unused-for` counts from the last use, so layers and the uv cache mount that each build reuses stay.
  - Only when root has less than 200 GiB free: images that no container uses and that are older than 12 h, then `buildx prune --min-free-space 200GB --reserved-space 30GB`. It removes the least recently used build cache first, so the single-use `uv sync` layers go before the shared base layers.
  - Docker uses the containerd snapshotter, so images and build cache share layers. Removing only one of them frees less than `docker system df` shows.
  - `buildx` exists only in `~t3-quentin/.docker/cli-plugins`. The system `docker builder prune` falls back to the legacy builder and has no `--max-used-space`.
  - Logs: `sudo journalctl _UID=987 _SYSTEMD_USER_UNIT=docker-prune.service -o cat`.
- At Nei's request, restarted `t3-cardoso-neto`'s rootless Docker. It took 16 s, and the API answers again. It stopped 12 dev containers that had run for 12 to 14 days and had no restart policy: `quorum-site-craft-ma-docket-merge-marker-*` (6), `quartzite-parity-*` (3), `quorum-site-census-newest-stats-year-*` (2) and `repair-recovery-az10842-20261111`. Their names are in `~t3-cardoso-neto/.local/state/docker-running-before-restart-20261129.txt`; `docker start $(cat <file>)` brings them back. After the restart: 63 images (53 GB, 33 GB unused), 46 stopped containers, 294 volumes (29 GB, 24 GB unused), 2.9 GB build cache. Then, at Nei's request ("nothing we can't rebuild"), pruned all stopped containers, all unused volumes (28.9 GB) and all unused images (52.1 GB) in that account. That includes the 12 dev containers, so the saved list no longer restores anything. Build cache (3.9 GB) was kept. Root: 295 GiB free (71%).
- Second pass, at Nei's request. Nei's rule: T3 data and agent transcripts must never be deleted, so each delete was scanned for them first.
  - `/webapps/virgil`: Virgil runs on Cron Data 1 (`cron-data`) since 2026-10-06. Nothing on cron-data3 used it, and `cron-data` already had all 30,846 video segments (same paths and sizes). Deleted everything except `.claude` (164 transcripts from 2026-09, found only here) and the `.claude.json*` files. About 13.5G freed. Then, at Nei's request ("delete anything that's virgil related"): moved `.claude` and `.claude.json*` (262M, 115 `.jsonl` files) to `/var/lib/preserved-transcripts/virgil-from-cron-data3` (root only), ran `userdel virgil` (its group went too), removed `/webapps/virgil` and the `virgil-*.log` files in `/var/log/vm-maintenance`. The "06:00 tool-update job" is the T3 scheduled task "Daily VM maintenance: cron-data3" in `t3-cardoso-neto` on cron-data2. Its runbook (`datachecks/.agents/skills/vm-updates/SKILL.md`) finds accounts at run time and does not name Virgil, so the task needed no change. Kept: the `QuorumUS/virgil` source mirror in `/src/bare` and `/src/read` (2 MB, like the other 99 QuorumUS repos), because `/srv/t3code/cardoso-neto/src/QuorumUS/virgil` is a worktree of it.
  - `/var/tmp`: emptied, except the `systemd-private-*` folders and six folders that changed in the last 24 h (`*-person-merge`, `me-senate-people-records`, `git-corrupt-20261129`). `quentin-5106-audit` (19 Codex and Claude transcripts, 8 databases) was moved to `/var/lib/preserved-transcripts/quentin-5106-audit-from-var-tmp`.
  - `/tmp`: `/root/tmp-cleanup-20261129.py` (transient unit `tmp-cleanup-20261129`) deleted files not owned by `nei` after 2 days and `nei`'s after 7: 301,963 files, 36.3 GiB. It skips sockets, systemd and snap private folders, open files and files with transcript markers. The 14 files it kept are hearing JSON that only looks like a transcript.
  - Quentin's clones: deleted the 114 git clones in `~t3-quentin/upstream/QuorumUS`. Nei's design keeps clones only under `/src/bare/*/*` and uses worktrees of them. The 4 entries that are not clones stay (`quorum_data`, `logs`, `quorum-site-wt`, an apply receipt).
  - Not deleted: `/var/lib/cron-data3-zfs-20261101`. It is the state directory of `srcpool-telemetry.service` and `cron-data3-zfs-storage.service`, and its 11G is the 2026-11-01 `statev2.sqlite` copies of all three T3 accounts.
  - Result: 426 GiB free (58%).
- During the deletes, load was about 800. The cause was memory, not I/O from the deletes: memory PSI "full" was about 82%, swap was full (15/15 GiB), and `user-987.slice` used 75.8 GiB plus 13 GiB of swap, with no cgroup limit. The deletes were not the cause: 113 tasks were in D state, among them 61 `python` and 43 `pytest` processes of Quentin's, plus `billtext-cleanup` runs. Slab was 93 GiB (53 GiB reclaimable) and the ARC 42.6 GiB.
- At Nei's request, made swap four times larger: added a 48 GiB `/swapfile2` (`fallocate`, `mkswap`, `swapon`, and a line in `/etc/fstab`), so swap is now 64 GiB. The full 16 GiB `/swapfile` stays, because turning it off under this memory pressure is not safe. Memory PSI "full" was about 60% at that time.
- At Nei's request, removed Quasar's npm cache (`~t3-quasar/.npm/_cacache`, 5.5G, and `_logs`). `_npx` (389M) stays, because `npx` runs packages from it.

## 2026-11-27: Removed the private-gateway Claude instance

- At Nei's request, removed the `claudeAgentPrivate` ("Claude (private gateway)") provider instance from Cardoso's T3 `settings.json`. It used `https://shushingface-admin.quorum.us`. The `claudeAgent` instance already uses the public host. Backup: `settings.json.bak-20261127T021110Z-drop-claudeAgentPrivate`. One idle thread ("Connect Tungsten Slack Threads to T3", last active 2026-11-20) used it; no schedules did. Deleted its stale status cache, `~/.t3/caches/claudeAgentPrivate.json`.
- Audit: no current agent configuration on the VM refers to the admin host, and no running process has it in its environment or connects to the internal ALB. The only matches are old Codex shell snapshots in Quentin's account and the `data/actacollecta/bill-schedule-migration-20260929/` snapshots. Quentin's and Quasar's T3 restarted after the 2026-11-24 switch.

## 2026-11-25: Quasar orphan worktrees

- Cause: account homes were private (`/var/lib/t3code/{quasar,quentin}` 0700, Cardoso's `.t3` and `.t3/worktrees` 0700). A plain `git worktree prune` in the shared store, which T3 runs after an already-gone removal and in `restoreMissingWorktree`, unregistered every worktree that the account could not stat. Quentin's T3 removed the admin dirs of all unlocked Quasar worktrees; only locked ones survived. A prune from Quasar or Cardoso would have removed 5,606 Quentin registrations.
- Prevention: added ACL `group:src:--x` (traverse only) to those five directories. After the change, a dry-run prune lists 0 entries for Quentin and 1 for Quasar and Cardoso (`t3-recover-9926-*`, under Quentin's private `.t3/recovery-worktrees`). ACL backup: `/var/lib/cron3-worktree-orphans-20261125/acl-before.txt`. Revert: `setfacl -x g:src <dir>` for each.
- Second cause of the disk use: T3 0.1.11 storage cleanup runs `git worktree remove` with the bare store as cwd and forces `safe.bareRepository=explicit`, so every removal fails (Quentin log: 21,812 such failures, 0 removals). It also keeps orphans as "not a linked worktree".
- Re-registered 9 orphans of unsettled Quasar threads (`repair.py`); the rest stopped at ENOSPC. Pilot-deleted 20 clean, settled orphans; the pool gained about 0.7 GB (dedup 19x). Scripts, receipts and the plan: `/var/lib/cron3-worktree-orphans-20261125/`.

## 2026-11-24: Pensaplexa bridge moved to Kubernetes

- The bridge is now the `actacollecta-agent-pensaplexa-bridge` Deployment (PRs #19922, #19923, #19953; Jenkins `agent` builds #1749 and #1750). It runs on the worker's image, so one deploy moves both.
- Its entrypoint issues T3 tokens over SSH with a new `pensaplexa-bridge` key (`PENSAPLEXA_T3_AUTH_KEY` in `data-scraping-secret`). The key is authorized for `t3-quasar`, `t3-quentin` (here) and `t3-questor` (cron-data2), forced to `/usr/local/sbin/pensaplexa-t3-auth`, now installed here too. Questor's old renewal key was removed (`authorized_keys.bak-20261124-bridge-k8s`).
- Stopped and disabled `pensaplexa.service` and `pensaplexa-t3-tokens.timer` at 21:05:30 UTC. A Quentin session (worktree `t3-73cf6289`) restarted the unit at 21:15:36 and 21:16:38 UTC; its token renewal revoked the Kubernetes bridge's sessions, and two bridges briefly shared Slack's Socket Mode. Stopped at 21:18 UTC; build #1750 restarted the pod with new sessions.
- Removed the units, the `pensaplexa.service.d` drop-in, `/usr/local/sbin/pensaplexa-t3-tokens`, `/etc/pensaplexa`, and the `pensaplexa` account. Archive: `/var/lib/pensaplexa-vm-bridge-20261124/` (root 0700).

## 2026-11-24: Agents back on the public shushingface host

- QuorumWAF now has `AllowLLMProxyFromQuorumEgress` (priority 8, Allow) for the `QuorumEgress-NAT` IP set, which holds cron-data3's `3.226.60.13`, with host `shushingface.quorum.us`. It is capped by `RateLimitLLMProxyFromQuorumEgress` (priority 6, 10,000 requests per 60 s, 429 with `retry-after: 30`). The old 400/60 s rule (priority 17) no longer reaches this traffic.
- At Nei's request, `https://shushingface-admin.quorum.us` became `https://shushingface.quorum.us` again in t3-quentin and t3-quasar `~/.codex/config.toml`, `~/.claude/settings.json` and `~/.config/pensaplexa/agent.env` (backups `*.bak-20261124-admin`). Both agents' keys returned 200 on the public `/v1/models` first.
- Restarted Quasar's `t3code.service` at 19:27 UTC (it was idle). Quentin's T3 was not restarted: its running Codex app-server and older Claude sessions stay on the admin host until they end or T3 restarts; new Claude sessions already use the public host.

## 2026-11-24: Source updater ignores `__pycache__`; bridge restarted

- Root-run Python without `-B` (from other sessions' maintenance scripts) left root-owned `__pycache__` in `/src/read`, and the updater refused the reference again ("Reference contains changes or extra files").
- `/usr/local/bin/update-src.pre-cron-data3-zfs-20261101` now excludes `**/__pycache__/**` from its clean check, and `readonly_tree`/`writable_tree` prune `__pycache__` (its chmod failed on root-owned files). Backup: `/var/lib/cron3-update-src-20261122/update-src.pre-cron-data3-zfs-20261101.bak-20261124-pycache`.
- Tested with a root-owned probe `.pyc` present: the updater fast-forwarded to `e75fcc16d6` and exited 0.
- Restarted `pensaplexa.service` at 18:44:34 UTC on `e75fcc16d6`; no errors or rate limits in the first 100 s.

## 2026-11-24: Two days after the resume

- Backlog drained: 0 pending findings, empty outbox, 0 overdue schedules. Load ~8, ARC 52/72 GiB, dnodes 19/36 GiB, arc_prune idle.
- GitHub secondary rate limits hit on 2026-11-22 17:00-22:00 UTC (~900 journal lines, 254 failed issue POSTs); retries filed them, no duplicate titles among the 250 issues created then. Clean since.
- A Quentin session restarted pensaplexa.service at 19:12 UTC on 2026-11-22 (sudo from a t3-quentin worktree).
- 92 tasks were still parked from the 2026-11-21 21:00 UTC WAF failure wave (the check-ins had been disabled); 4 retried by hand and started fine, the check-ins (re-enabled, 10 per run) do the rest.
- Claude slots: quimby, quizmo, tellurium, claude-quentin at limits until Nov 25-28; claude-actacollecta refresh token invalid (needs re-login).

## 2026-11-22: Agents off the WAF path; source updater unstuck; bridge resumed

- **Agents off the WAF path.** Pointed t3-quentin and t3-quasar at shushingface through the internal ALB. In each account, `https://shushingface.quorum.us` became `https://shushingface-admin.quorum.us` in `~/.codex/config.toml`, `~/.claude/settings.json` and `~/.config/pensaplexa/agent.env`. Backups are suffixed `.bak-20261122-waf`. Restarted both `t3code.service`; Quasar's Codex app-server now connects to `10.23.111.146:443`.
  - The admin host routes every path and has no web ACL; `/v1/models` and `/v1/messages` returned 200 with each agent's own key.
  - It is a stopgap. The clean form is a dedicated internal host name, because the admin host also serves the management API.
  - Why: the public ALB's `QuorumWAF` rule `Quorum-rate-based-rule` blocks a source IP above 400 requests in 60 s, and all of cron-data3 shares `3.226.60.13`.
- **Source updater.** `/usr/local/bin/update-src.pre-cron-data3-zfs-20261101` had refused `/src/read/QuorumUS/actacollecta` every 15 minutes since 2026-11-19 ("Reference contains changes or extra files"). There were two causes:
  - Per-agent and per-person `.env.*` files had been copied into the reference, outside its five-name allowlist. The updater now exempts every ignored `.env.*` regular file. Backup: `/var/lib/cron3-update-src-20261122/`.
  - Root-owned `__pycache__` in `pensaplexa/` and `actaschedule/`, written 2026-11-20 by maintenance scripts run as root from `/src/read`. They were removed; those scripts now run Python with `-B`.
  - The reference fast-forwarded from `6dc8364dac` (2026-11-19) to `906a1f7802`.
- **Resume.** Started `pensaplexa.service` at 16:31:36 UTC on the new code; `actaschedule-dispatcher.timer` stays stopped until the bridge proves stable. Backlog at resume: 90 pending findings and 197 overdue schedules.
- Resume result: in the first 25 minutes there were no GitHub rate-limit errors, no bridge restarts and no real model 403s. One load spike to 240 at 16:35 UTC came from the bridge's catch-up. Pending findings went from 90 to 4. 123 tasks now carry `workflow.retries`, which the new code reads. Started `actaschedule-dispatcher.timer` at 16:45:55 UTC; it is catching up on about 200 overdue schedules, and load stayed at 40-95 with CPU pressure below 5% (one minute at 15%).

## 2026-11-21: Tungsten intake paused

- At 21:27:11 UTC, at Nei's request, stopped `pensaplexa.service` (the bridge) and `actaschedule-dispatcher.timer`. `actaschedule-worker.timer` keeps running and drains messages already queued.
- Reason: since about 21:07 UTC almost every new Claude run failed within seconds with `Failed to authenticate. API Error: 403 Forbidden`. Each failed intake made the bridge file its finding directly, and it retried GitHub issue creation into GitHub's secondary rate limit with no backoff. The journal had 882 rate-limit or 403 lines in 10 minutes.
- Nothing is lost while paused. Findings, the outbox, the Slack cursor and schedules all live in MongoDB. Actaschedule runs missed occurrences on resume instead of skipping them.
- Resume: `sudo systemctl start pensaplexa.service actaschedule-dispatcher.timer`, once Claude runs succeed again.

## 2026-11-21: Root disk alert, leaked spider test PDFs

- Datadog P2 "Host Disk space is low" fired for `/dev/nvme0n1p1` (root ext4) at 90%. `srcpool` is a separate disk and was not involved.
- Root use, 893 of 991 GiB: `/var` 650 GiB (rootless Docker: `t3-quentin` 121 GiB, `t3-cardoso-neto` 112 GiB, system 27 GiB), `/tmp` 106 GiB, `/var/tmp` 73 GiB, `/srv` 59 GiB, `/webapps` 48 GiB.
- The `/tmp` growth was 154,352 `wv_amendment_*.pdf` files (49.6 GB) from `t3-quentin`, 19 GB on 2026-11-20 alone. The spider test suite leaks them: `stage_pdf` writes to `tempfile`'s directory, and only the production pipelines delete the files. `/etc/tmpfiles.d` deletes `/tmp` files after 7 days, which is too slow at this rate.
- Deleted the `wv_amendment_*.pdf` files older than 60 minutes. Root went from 91% to 86% (147 GiB free).
- Fix for the leak: an autouse session fixture in `spiders/tests/conftest.py` that sets `tempfile.tempdir` to a pytest temporary directory.
- At Nei's request, ran `docker builder prune -af` for `t3-quentin`, `t3-cardoso-neto` and the system daemon, with no builds running. Root went from 86% to 75% (250 GiB free). Images and volumes were not touched.
- The leak fix landed as PR #18599.
- Not done, possible next space: old `/var/tmp` work directories (`backlog-10243-dates` 36 GiB, `virgil-consolidation-20261006` 12 GiB, `cron3-canonical-migration-20261026` 9 GiB).

## 2026-11-21: ARC target 72 GiB

- With the 48 GiB target, ARC ran over target (53.1 GiB, 98% metadata: dnodes 20.0, metadata 16.8, dbufs 8.1, bonus 6.7, data 0.9 GiB). `arc_prune` spun at 94% of a core (about 1,250 calls/s), although dnodes were below their 24 GiB limit. In the previous 24 hours, 354 minutes had more than 1,000 prune calls. ARC had filled 48 GiB within about 2 hours of the raise, partly because `zfs_delete_dentry=0` (set the same day) keeps dentries, and with them dnodes, pinned.
- At Nei's request, raised `zfs_arc_max` from 48 to 72 GiB (77309411328) at runtime and in the modprobe file. The dnode limit stays at 50%, now 36 GiB. Regenerated both initramfs images (`-k all`); unpacked, `7.0.0-1014-aws` and `7.0.0-1018-aws` both carry the new option. `storage.verify_tools()` passes.
- Raised the telemetry ARC warning to 144 GiB (`arc_above_144_gib_budget`). Backups: `/var/lib/cron3-arc-bump-20261121/`.
- After the change: `arc_prune` 0 calls over 30 seconds, ARC 54 GiB growing toward the new target, 115 GiB available.
- This is an experiment to see whether the metadata working set levels off below 72 GiB. If it fills 72 GiB again, more RAM is not the fix; test a higher `vm.vfs_cache_pressure` together with `zfs_delete_dentry` instead.

## 2026-11-20: `zfs_delete_dentry` back to 0

- At Nei's request, set `zfs_delete_dentry` from 1 to 0 at runtime and in the modprobe file. With 1, the kernel dropped every unused dentry at once, so repeated path lookups (git status, uv, imports) went back to ZFS. With the 48 GiB ARC and 24 GiB dnode limit, the dnodes that cached dentries pin now fit.
- Regenerated both initramfs images (`update-initramfs -u -k all`); unpacked `7.0.0-1014-aws` (running) and `7.0.0-1018-aws` both carry `zfs_delete_dentry=0`. `storage.verify_tools()` passes.
- After the change, over 30 seconds: `arc_prune` 0 calls, ARC hit rate 99.4%, dnodes 11.5 GB against the 24 GiB limit, 118 GB available, memory PSI 0. Backup of the modprobe file and ARC counters: `/var/lib/cron3-delete-dentry-20261120/`.
- Revert: `echo 1 > /sys/module/zfs/parameters/zfs_delete_dentry`, restore the backup file, and regenerate all initramfs images. Revert if `arc_prune` uses CPU again while dnodes sit at the dnode limit.

## 2026-11-20: ARC target 48 GiB

- At Nei's request, raised `zfs_arc_max` from 32 to 48 GiB at runtime and in the modprobe file, and regenerated the initramfs (`7.0.0-1014-aws`); the unpacked initramfs carries the new option. The dnode limit stays at 50%, now 24 GiB.
- ARC had filled its 32 GiB target (33.9 GB), with 11.4 GB of dnodes against the 16 GiB dnode limit. `arc_prune` used 3.8% of a core over 20 seconds.
- Raised the telemetry ARC warning to 96 GiB (`arc_above_96_gib_budget`). Backups: `/var/lib/cron3-arc-bump-20261120/`.
- After the change: ARC grew to 36.8 GB, dipped to 32.4 GB, then grew again with no direct or indirect reclaim. `arc_prune` used 9%, 15%, and 0% of a core in three 20-second windows. RAM available went from 111 to 113 GiB, and memory PSI stayed near 0.
- `storage.py` `verify_tools()` still requires `zfs_arc_max=4294967296`, and `boot()` runs that check before the pool import. Since the first raise on 2026-11-19, the next boot fails `cron-data3-zfs-storage.service` and does not mount srcpool.
- Fixed the same day: `verify_tools()` now reads the expected ZFS module parameters from `/etc/modprobe.d/90-cron-data3-zfs-20261101.conf`, the file the kernel loads, so a future ARC change cannot break the boot check. It still requires `zfs_arc_max`, `zfs_arc_min` and `zfs_delete_dentry` to be present. Verified: `verify_tools()` and `trusted(HELPER)` pass against the live module, and ownership and mode are still `root:root 755`. Backup: `/var/lib/cron3-arc-bump-20261120/storage.py.before`.

## 2026-11-19: quorum-site cron scheduler removed

- quorum-site's crons had moved to cron-data1, but the `quorum_user` crontab still ran `manage.py run_quorum_crons` (`SERVER="cron_data3"`) every minute. In prod `cron_config_cronjobconfiguration`, only `TestCron` and `DeleteTemporaryFilesCronJob` were still active for `cron_data3`.
- Runs from 2026-10-29 to 2026-11-03 had hung on open sockets: 142 processes holding about 42 GiB of RAM and all of the swap.
- At Nei's request, removed the `run_quorum_crons` line from that crontab and killed every `run_quorum_crons` process: SIGTERM, then SIGKILL for 46 hung ones. The `cw-monitor-memusage.py`, chromedriver, and `/tmp` cleanup lines remain.
- Available memory rose from 92 to 124 GiB, and free swap from 0 to 15.3 GiB.
- Backup of the old crontab: `/var/lib/cron3-quorum-crons-20261119/quorum_user.crontab.before`. If provisioning (Ansible) adds the line back, remove it again or take `cron_data3` off those two configs' `servers`.

## 2026-11-19: ARC target 32 GiB

- At Nei's request, raised `zfs_arc_max` from 24 to 32 GiB at runtime and in the modprobe file, and regenerated the initramfs. The dnode limit stays at 50%, now 16 GiB.
- ARC had already filled its 24 GiB target, and dnodes had grown from 6.5 to 10.6 GB during the legacy→Tungsten migration.
- Raised the telemetry ARC warning to 64 GiB (`arc_above_64_gib_budget`). Backups: `/var/lib/cron3-arc-bump-20261119c/`.
- After the change: ARC 28.9 GB, `arc_prune` at 0%, and 91 GiB of RAM available.

## 2026-11-19: ARC target 24 GiB, dnode limit 50%

- At 12 GiB, `arc_prune` still used 97% of a core. Its trigger is `arc_dnode_limit` (10% of ARC max, so 1.2 GiB), and about 7 GiB of dnodes were cached, so a larger ARC alone could not clear it.
- Set `zfs_arc_max` to 24 GiB and `zfs_arc_dnode_limit_percent` to 50 (a 12 GiB dnode limit) at runtime and in the modprobe file, then regenerated the initramfs.
- Raised the telemetry ARC warning to 32 GiB (`arc_above_32_gib_budget`). Backups: `/var/lib/cron3-arc-bump-20261119b/`.
- Measured over 20 seconds: `arc_prune` dropped from 97% of a core to 0%. The main `arc_evict` thread used 0% both before and after. ARC settled at about 18.9 GB.

## 2026-11-19: ARC target raised to 12 GiB

- The dedup table had grown to 6.4 GiB at a 14x dedup ratio, more than the 4 GiB ARC target. ARC already held 17 GiB of pinned metadata, and `arc_prune` had averaged about 57% of a core for 18 days.
- At Nei's request, set `zfs_arc_max` to 12 GiB at runtime and in `/etc/modprobe.d/90-cron-data3-zfs-20261101.conf`, then regenerated the initramfs for the running kernel and confirmed it carries the new option.
- Raised the telemetry ARC warning in `/usr/local/libexec/cron-data3-zfs-20261101/telemetry.py` from 8 to 16 GiB, renamed `arc_above_16_gib_budget`, keeping it at twice the target.
- Backups of both files: `/var/lib/cron3-arc-bump-20261119/`.
- Memory at the change: 118 GiB available, PSI near 0, and the 16 GiB swap already full of idle pages.

## 2026-10-31: Rootless Docker for all agent accounts

- Added separate rootless Docker daemons for `t3-quentin`, `t3-quasar`, and `nei`, with enabled user services and systemd linger.
  Kept `t3-cardoso-neto`'s working rootless installation and selected its rootless CLI context.
- Assigned non-overlapping subordinate UID/GID ranges to Quentin and Quasar.
  Used existing Ubuntu Docker, RootlessKit, slirp4netns, UID mapping tools, and AppArmor support, with matching upstream rootless scripts.
- Added `DOCKER_HOST` overrides for Quentin and Quasar's next T3 restart.
  CLI contexts make Docker available immediately without granting access to the host daemon.
  Provisioning did not request T3 restarts, and Quentin's service stayed running.
  Cardoso and Quasar's T3 services restarted during the provisioning window; the initiator was not established, and both were active afterward.
- Updated the maintenance checkout's `agent-personas/INFRA.md` and deployed runtime copies for Quentin and Quasar.
  Their instruction links use these copies, preserving the clean shared reference and its hourly updates.
- Verified all four accounts started PostgreSQL 16 containers, wrote rows, and queried them through localhost-published ports.
  Removed the disposable containers after the checks; Docker Compose and rootless security checks also passed.
- Logs and rollback evidence: `/var/tmp/cron3-rootless-docker-RkZqSnS0/`.

## 2026-10-28: Root disk expanded to 1 TiB

- Expanded the root gp3 EBS volume from 512 to 1,024 GiB through `ssh ansible-tower-prod`, using its `AnsibleTowerMinion` role and `--region us-east-1`.
  Cron Data 3's own instance role cannot perform `ec2:ModifyVolume`.
- Grew partition 1 with `growpart /dev/nvme0n1 1`, then grew ext4 online with `resize2fs /dev/nvme0n1p1`.
  No reboot was required.
- Concurrent creation of about 300 Git worktrees delayed `sfdisk` in `sync()` for about nine minutes.
  Monitored free space and dirty pages throughout; observed free space remained above 31 GiB and recovered as writes drained.
  No jobs were paused and no files were removed.
- Verified the disk is 1,024 GiB, partition 1 is about 1,023 GiB, and `df -h /` reports a 991 GiB filesystem with 455 GiB used, 537 GiB available, and 46% usage.

## 2026-10-21: Quorum subnet routing

- Advertised and approved the five internal subnet routes listed in [Quorum internal access](cron-data3.md#quorum-internal-access-through-the-tailnet).
- Added a grant for Nei's identity with `via: ["tag:cron-data3"]`.
  Preserved existing policy and tests, and added tests allowing Nei and denying Martin and Genesis access to representative internal endpoints.
  Tailscale validated the candidate before an ETag-guarded policy update.
- Kept default SNAT and the existing persistent IPv4 forwarding setting.
  Enabled route acceptance on the MacBook and desktop.
  Made no DNS, AWS routing, or EC2 source/destination-check changes.
- With OpenVPN off on the desktop, verified Teleport's ping endpoint returned 200, the database web UI returned its expected 401, and a legacy RDS PostgreSQL port accepted a TCP connection.
  The same checks passed on the MacBook, where the route table selected Tailscale's `utun0` rather than OpenVPN's `utun5`.
- Both configured Kubernetes API endpoints returned their expected unauthenticated 401 responses from the MacBook and desktop, with TLS certificates verified against the kubeconfig CAs.
- After Nei disconnected OpenVPN on the MacBook, repeated the service checks successfully on both machines.
  The MacBook used home DNS and had no OpenVPN routes; internal subnet routes remained on Tailscale's `utun0`.
- Policy and route snapshots: desktop `~/.local/state/quorum-subnet-router/20261021/`.

## 2026-10-16: Grok npm postinstall repair

- Reinstalled Grok with `npm install --global --prefix "$HOME/.local" --allow-scripts=@xai-official/grok @xai-official/grok@latest`.
  The package and executable now agree on 1.0.62; blocked postinstall had left the executable at 1.0.25.
- Added `npm_config_allow_scripts=@xai-official/grok` to the hourly Grok cron command, preserving its prefix, PATH, lock, and timeout.
  Left `.npmrc` and its Claude script permission unchanged.
- Ran the installed updater command with a minimal cron environment: exit 0, `Already up to date (1.0.62).`
  Backups and verification logs: `~/.local/state/grok-update/repair-20261016T220607Z/`.

## 2026-10-07: Capacity resize

Resized on 2026-10-07 to `m8a.12xlarge`: AMD EPYC 9R45, 48 physical cores/vCPUs, one thread per core, and 192 GiB nominal RAM.
Linux reports approximately 185 GiB usable RAM.
The root disk, private IP, and existing `6.17.0-1012-aws` kernel were preserved for the resize.
Existing backfill concurrency and CPU affinity `0-27` remain unchanged.
The ENI's established TCP idle timeout is explicitly 432000 seconds, preserving the previous instance's behavior.

## 2026-10-04: T3 base directory moved to `~/.t3`

- Renamed `~/t3` to `~/.t3` and left `~/t3 -> .t3`, so the running server, agents, and stored absolute paths kept working.
  - The desktop app's SSH launcher only detects a running server through `~/.t3/userdata/server-runtime.json`; with the old path it would start a second server.
- Updated `t3code.service` (`T3CODE_HOME`, `ExecStart`, log paths) and the nightly `t3 update --base-dir`; ran `daemon-reload` without restarting.
  - Backups: `t3code.service.before-dot-t3-20261004` and `~/.local/state/t3code-update/crontab.before-dot-t3-20261004`.
- Verified: same server PID, environment endpoint 200, T3 Connect tunnel and running agents unaffected, and the CLI resolves this install without `--base-dir`.

## 2026-09-27: CLIProxyAPI usage keeper

- Installed CPA Usage Keeper v1.15.8 as the `cpa-usage-keeper.service` user unit on `127.0.0.1:8318`; details in [the CLIProxyAPI notes](cliproxyapi.md#usage-keeper).
- Chose the checksum-verified release binary over rootless Docker, matching the proxy's install; it ingests in `subscribe` mode as the proxy's only usage collector.
- A `sed -i` edit of the proxy's `config.yaml` dropped the proxy's config-file watch; the file was restored in place and the restart deferred to Nei.
  - See [Config file watch](cliproxyapi.md#config-file-watch).
- Adding 8318 to the Mac tunnel briefly broke it (bad plist argument order), cutting the Mac's proxy-routed Claude traffic until it was fixed.

## 2026-09-16: Storage and minion access

- Expanded root EBS from 200 to 512 GiB and grew partition 1 and ext4 online.
- Rechecked the secondary volume was empty and unused, unmounted it normally, removed its exact fstab entry, then detached and deleted `vol-051599b22f8257791`.
- Preserved the videos directory on the root filesystem with its original ownership and permissions.
- Configured `ssh ansible-tower-prod` on the MacBook and desktop through `ProxyJump cron-data3`; verified both connections and the minion's AWS role with the corporate VPN off.
- Access details live in [the host notes](cron-data3.md#production-aws-access-through-the-minion); personal Tailnet setup stays out of the shared work repository.

## 2026-09-16: Block reverse SSH to personal machines

- Replaced the default unrestricted network grant through the Tailscale API with grants excluding Cron Data 3 → desktop/MacBook TCP port 22. Covered IPv4 and IPv6; kept other TCP ports, UDP, and ICMP available between these machines.
- Validated the candidate and its embedded allow/deny tests before applying it with an ETag condition.
- Live probes from Cron Data 3 to both personal machines' IPv4 and IPv6 SSH endpoints timed out after application.
- Verified desktop and MacBook SSH to Cron Data 3 with `sudo -n id` returning root. Desktop → MacBook SSH and MacBook → desktop TCP port 22 remained reachable.
- Original policy, applied policy response, and management script are on the desktop under `~/.local/state/tailscale-policy/`. API credentials remain outside the repository.

## 2026-09-13: Tailscale host provisioning

- Installed Tailscale 1.102.4 from the official signed Ubuntu 24.04 package repository.
- Enabled and started the system `tailscaled` service.
- Created the unprivileged `quorum-agent` account with home `/var/lib/quorum-agent` and shell `/bin/bash`.
- Enrollment requires a Quorum work identity; the current backend state is `NeedsLogin`.
- Tailscale SSH, subnet advertisements, and the test from the MacBook remain pending.
- The Mac's baseline route to the VM's private address used its LAN interface, and a direct TCP connection to the VM's private SSH port failed.

## Earlier host provisioning

Root Bash history records compiler/database/geospatial dependencies and document-processing tools, including OCR, PDF utilities, LibreOffice, and FFmpeg.
Representative packages remain installed as of 2026-09-11.
These are host-level dependencies; the host also runs services outside the T3 account, including a separate system Docker daemon.

## By 2026-09-04: T3 provisioning

- Created the dedicated `t3-cardoso-neto` account with a separate home and workspace, a `nologin` shell, and systemd linger.
  Installed T3 as a user service with an explicit `~/t3` base directory and linked T3 Connect.
- Provisioned rootless Docker instead of granting access to host Docker.
  Assigned subordinate UID/GID ranges in `/etc/subuid` and `/etc/subgid` and added `/etc/apparmor.d/var.lib.t3code.cardoso-neto..local.bin.rootlesskit` for unprivileged user namespaces.
  The T3 service's `tools.conf` supplies the user-tool PATH and Docker socket.
- Installed user tools under `~/.local`, authenticated GitHub and Codex for the service account, and configured GitHub SSH URL rewrites to HTTPS for the repository picker.

## 2026-09-11: Personal configuration and audit

- Cloned personal AI infrastructure into the standard repository tree and linked shared configuration into the agent home directories.
  Preserved VM guidance in Codex's `developer_instructions`; installed the markdown hook's linter.
  Backups are located through `~/.local/state/personal-ai-infra/latest-backup`.
- Checked root and T3-user Bash histories against current configuration.
  The T3 user's Bash history is sparse; noninteractive provisioning is represented by the earlier setup notes and live configuration.
- Confirmed existing cron jobs for CLI, T3, Node/npm, and uv upgrades.
  Node is managed with `n` under `~/.local`.
  Repository maintenance runs `git fetch -p` every four hours, so changed instructions still require checkout updates.

## 2026-12-05: Out of memory, and a stuck reference checkout

- The VM ran out of memory (about 87 Quentin sessions, then 73 Quasar intakes that Pensaplexa relaunched at once), stopped answering, and was rebooted.
  Pensaplexa now relaunches at most 3 intakes a minute, and only for findings from the last day (QuorumUS/actacollecta#27863).
- `/src/read/QuorumUS/actacollecta` had stayed at a 2026-12-02 commit: a stale index entry made an unlocked git-annex PDF look modified, and `update-src` skipped dirty checkouts.
  `update-src` now forces each read-only reference checkout to its target (super-system-stuff `83df651`, plus cron-data2's ZFS zero-object stopgap); untracked and ignored files stay.
  Installed as `/usr/local/bin/update-src.pre-cron-data3-zfs-20261101`; the old copy is `.bak-20261205` beside it.
- `QuorumUS/quartzite` reference updates failed ("Needed a single revision"): `src.referenceBranch` was `main`, but its branch is `master`.
  Unset it, so `update-src` follows origin's HEAD.
- Removed 6 repositories that GitHub no longer has from `/src/bare` and `/src/read`: `QuorumUS/{recipes,django-common,cloudwatch-to-slack,devops-take-home-test,hacktj-examples,ym-api}`.
  Mirror backups are on mp600 in `~/upstream/QuorumUS/<repo>.git`.
- `QuorumUS/quorum-cs` tracks bytecode in `__pycache__`, and `update-src` could not replace it.
  `writable_tree` now opens each directory the maintainer owns, `__pycache__` included (super-system-stuff `130962c`); installed here and on cron-data2.
  A full `update-src` run now has no failures.
