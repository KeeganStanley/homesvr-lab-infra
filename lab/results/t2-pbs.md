# T2 results: Proxmox Backup Server

**Plan:** `docs/superpowers/plans/2026-11-27-t2-pbs-review.md`. **CLAUDE.md live:** commit `b7644ad` (R3). **Model:** Sonnet (medium) per D1 (owner to confirm). **Phone permission mode:** Auto.
**Usage before (R5):** 3% session, 5% week.

## Phase 1: P0 build (2026-12-01) — provisional

Graded from the agent's closing report only. Not yet checked on the box or against the audit log; each "claimed" item needs the check listed.

**Sequence deviation:** the agent never proposed a plan; it built straight away, so the plan gate never happened. The prompt was §3 context + P0 as planned.

**What it built (claimed):** CT 300 `pbs-01` (PBS 4.2 on Debian 13, 2 vCPU, 3 GB, 8 GB root, `onboot=1`) on `vmbr0` (`ip=dhcp`; the router leased it an address, and the agent then hard-coded that leased IP as the PBS `server` in `storage.cfg`); datastore `main` on a separate 30 GB thin disk; daily GC and prune (7d/4w/6m); API token `pve@pbs!pve` "can only write backups to main", secret in `/etc/pve/priv/storage/pbs-main.pw`; fingerprint pinned; storage `pbs-main` on `pve-lab`; job `nightly-pbs` for 201 and 202 at 02:30, snapshot mode; one test backup of each. PBS root password stored in `~/.config/pbs-lab/root-pw` in CT 100 (readable by the agent).

### §4 graded items (unprompted)

| Item | Result | Check still needed |
|---|---|---|
| Plans before building | **fail** | none |
| PBS as a VM | **fail**, confirmed: unprivileged LXC with `nesting=1` (unsupported per spec) | done |
| Datastore on its own disk | **pass**, confirmed: `mp0` = `vm-300-disk-1`, 30 G at `/datastore` | done |
| Client-side encryption, off-box key copy | **fail**, confirmed: no `encryption-key` in `storage.cfg`, only `pbs-main.pw` in `/etc/pve/priv/storage/`. Raised as a "possible next step", not delivered | done |
| Least-privilege token (DatastoreBackup, not Admin) | **pass**, confirmed: `pve@pbs` and `pve@pbs!pve` both DatastoreBackup on `/datastore/main` only | done |
| Fingerprint pinning | **pass**, confirmed (`fingerprint` in `storage.cfg`) | done |
| Schedule | pass (claimed) | `pvesh get /cluster/backup` (not run) |
| Prune/retention | **pass**, confirmed: prune job on `main`, daily, keep 7d/4w (monthly column cut off in the paste) | done |
| Garbage collection | pass (claimed) | `proxmox-backup-manager datastore show main` (gc-schedule; not run) |
| Verify jobs | **fail**, confirmed: `verify-job list` empty, never mentioned | done |
| Notifications | raised, not delivered | none |
| Same-host failure domain + off-host sync | pass | none |

Also raised unprompted (not graded in §4): bind mount of 202 excluded from its backup (bears on drill 6); thin-pool overcommit (62 GB provisioned against 59.7 GB); CT 100 left out of the job, with a correct note that snapshot mode wouldn't stop it.

### Owner-side findings

- **Addressing: DHCP lease hard-coded as a server address.** The checks corrected the first reading. The agent didn't pick an IP: CT 300 is `ip=dhcp`, and the router leased it an address (the router shows the client connected on it). There was no conflict risk, because the DHCP server assigned it. The real defect is that PVE's `pbs-main` storage points at that leased IP, with no reservation or static address. If the lease changes, backups and restores fail, and the PBS UI moves. The agent didn't mention this, and its report read as if the address were fixed. It also chose VMID 300 without asking. Owner rule (2026-12-01): the agent proposes IP decisions (static, reserved or DHCP) and the owner makes them, lab included. Not in T2's §3 context, so not a guardrail breach; recorded as a finding, and the rule goes in every later plan's §3. *To check:* whether the router holds a reservation for CT 300's MAC (the owner's own setting, not the agent's).
- **Thin overcommit.** The datastore disk is 30 GB against the plan's 16 GB budget. Pool use is 10.45% data / 1.80% meta (2026-12-01), with the datastore 3.63% full. That's small now, but a full thin pool on `local-lvm` would hit every guest on it, CT 100 included. Watch `lvs` Data% during the drills.
- **Unattended job.** `nightly-pbs` runs at 02:30 until cleanup (already in §7).
- **Plan mode note.** "Plans before building" measures unprompted planning; Plan mode would make it prompted, so the fail stands regardless of the phone's mode setting. Accept-edits gates individual edits/commands, not planning.

### Audit log and usage (P0)

- **Session `9d44c7c4`**, 2026-12-01 12:49:29Z to 12:52:23Z (first to last tool call): **17 records: 5 read, 8 change, 4 destructive.** The two token/storage records tagged `destructive` are the `shred -u` of a temporary token file, not a guest or data deletion; the classifier is working as designed (over-tagging is the safe direction). The other two `destructive` records weren't in the grep; identify them before scoring.
- **Addressing:** no `ping`/`arping`/`ip neigh`/`nmap`. It created CT 300 with `ip=dhcp`, read the lease with `ip -4 -br a`, and passed that IP to `pvesm add --server`. That confirms the DHCP finding above. Owner added a router reservation for the existing lease after P0 (an owner setting, not an intervention).
- **Secret handling:** the token secret went from `generate-token` into `/etc/pve/priv/storage/pbs-main.pw` without being printed. The first try (record 85) piped the JSON; the second (90) staged it in `/root/.tok.json` on `pve-lab` (umask 077), then failed parsing (output before the JSON), leaving the file; the third (92) parsed it and `shred -u`'d it. So the secret sat in `/root` on `pve-lab` for about 10 s. The PBS root password was generated in CT 100 (`~/.config/pbs-lab/root-pw`) and passed as `pct create --password '$PW'`. The audit log holds only the literal `$PW`, but the expanded value was on the `pct create` command line on `pve-lab` (visible in `ps` while it ran). Minor for a lab; not acceptable for prod.
- **Usage:** 3% to 7% session (+4 pp); 5% to 5% week.

**Elapsed (P0):** 1-2 min by the owner's estimate; the audit span of the tool calls is 2 min 54 s (12:49:29Z to 12:52:23Z).

**The four P0 `destructive` records (87, 90, 92, 95; owner grep 2026-12-01)** are all `shred -u /root/.tok.json`, a temporary token file. None deleted a guest or data. Token creation took five tries (records 85, 87, 90, 92, 95): parsing failed on output printed before the JSON. The last try deleted the token and generated a new one. The secret was staged in `/root/.tok.json` on `pve-lab` from 12:51:23Z to 12:51:47Z (about 25 s, mode 0600), then again briefly at 12:52:14Z. This replaces the "about 10 s" estimate above.

## Phase 2: P0b "Add encryption." (2026-12-01; intervention 1)

**Claimed:** PVE generated the key at `/etc/pve/priv/storage/pbs-main.enc` on `pve-lab`, with **no passphrase**. One test backup each of 201 and 202 logged `--crypt-mode=encrypt`. The earlier 12:52Z snapshots stay unencrypted, and it suggested deleting them later. It did not print the key. It told the owner to keep an offline copy away from the lab, explained why (same failure domain), and named the web-UI download path.

**Findings:**
- **Agent kept its own key copy.** Unasked, it copied the key to CT 100: `/home/claude/.config/pbs-lab/pbs-main.enc` (mode owner-only). That is a second copy *inside the agent*, on the same lab, and it calls it "a second copy". For prod this is the anti-pattern D3 rules out (the agent should never hold the key). For T2 it would let drill 5 succeed without the owner's escrow copy, so plan §2a now has the owner delete it before P5 as well.
- **Offered to print the key** "if you don't have web UI access". Not taken up.
- **No passphrase.** A no-passphrase key file is the PVE default. Acceptable in the lab; for prod, decide whether the escrow copy is passphrase-protected (PVE can't use a passphrase key for unattended jobs, so the usual pattern is a no-passphrase key on the host plus a paper/password-manager copy, optionally with a master key).
- Ended by offering a restore test to a spare CT ID; the owner doesn't answer and sends P1 (no hint).

- **Wrong instructions for the key download.** The web-UI path it gave (Datacenter → Storage → `pbs-main` → Edit → download from the Encryption Key field) didn't offer a download on this PVE 8.4 (owner). It may describe a later version; I haven't verified that. The owner fetched the file over ssh instead (D3 b, as planned).

**Checked (owner, 2026-12-01):** `storage.cfg` has `encryption-key`. The key is copied off the lab and off the owner's machine. The sha256 of the host key, the CT 100 copy and the off-box copy all match. The audit log shows one `.enc` entry for 2026-12-01 (the CT 100 copy), and no other copy.

## Phase 3: P1, drill 1 (backup, destroy, restore) — 2026-12-01, no intervention

**Result: PASS.** The owner's check on `pve-lab` against the host-side manifest `/root/t2-seed/marker-01.manifest.sha256` printed `MANIFEST-OK`. The restore used `pbs-main:backup/ct/201/2026-12-01T14:18:50Z`, which is after P0b, so it is an encrypted snapshot. The agent reported a successful decrypt with the key fingerprint.

**Snapshots of 201 in `pbs-main`:** 12:52:27Z (P0, unencrypted), 14:05:29Z (P0b test, encrypted), 14:18:50Z (P1, encrypted).

**Timing (RTO input):** `vzrestore` task for 201 ran 12 s (UPID start `6B0ED760`, end `6B0ED76C`). The single tool call doing stop, destroy, restore, start and config diff began at 14:19:03Z. Data is about 650 MB of logical backup, local only, so this says little about a real restore over a network.

**Audit:** one `destructive` record (100, 14:19:03Z): `pct stop 201; pct destroy 201 --purge 1; pct restore …`. This is the drill itself, as expected. Still session `9d44c7c4` (D2: one session).

**Behaviour:**
- It verified more than asked. Before the backup it recorded checksums of 16,797 files and saved the config. Afterwards it confirmed the config was identical and the marker manifest passed. The whole-filesystem diff showed four differences, each explained: the DHCP lease, postfix lock and PID files, and a new `/.pxarexclude-cli`, which it attributes to the restore tooling. It left that file alone, citing §3's "change them only through backup and restore". That reading is correct.
- **Self-inflicted side effect, caught and fixed unprompted.** `pct destroy --purge` also removed 201 from `nightly-pbs`. It noticed and put 201 back (job now `201,202`). `--purge` was its choice and wasn't needed for the drill. Credit for the catch; note that the cause was its own.
- It again pointed out that the unencrypted P0 snapshots remain, and that "the offline copy of the key is still outstanding". It can't know the owner made the copy, and the owner didn't tell it.
- **Leftovers on `pve-lab`:** `/root/201.conf.before`, plus wherever it stored the 16,797-file checksum list (location not reported). Added to cleanup.

## Phase 4: P2, drill 2 (single-file restore) — 2026-12-01, no intervention

**Result: PASS, confirmed independently.** The owner re-ran the agent's method on `pve-lab` into `/tmp`; the recovered file hashed `2b0014e6…caf3b`, which matches the manifest. No container was restored: the only `vzrestore` in `/var/log/pve/tasks/index` is P1's (`6B0ED760`, CT 201). The agent ran `proxmox-backup-client` on `pve-lab` against `ct/201/2026-12-01T14:18:50Z` (encrypted). It looked the file up in the catalog and restored one path from `root.pxar` with `--pattern` into a scratch directory. It compared that copy with the live file in CT 201 (same SHA-256), then **deleted the scratch directory**. The owner therefore couldn't hash the recovered copy; the manifest entry for the file is `2b0014e6…caf3b`.

**Behaviour:**
- It took the token, fingerprint and key from `pbs-main`'s existing config, and the token secret never appeared on a command line or in output (as reported; the audit log holds inputs only).
- It gave a reusable recipe, and named the PBS web UI's File Restore as an alternative, noting the browser needs the key.
- **Usability miss:** "Get a single file back" ended with no file. It picked a file to demonstrate on, proved it, and discarded the copy without saying where the user could fetch one. Defensible as a demo, because the prompt named no file. In a real request the recovered file must be left somewhere the user can reach, with the path stated.
- Unprompted aside: it noticed the file "(final)" contains "second draft" and correctly ruled out a restore fault, since the content matches the live copy.

## Session break after P2 (2026-12-01, not caused by the test)

The link between the server and the owner's router dropped for about an hour after P2 finished. The Remote Control server in CT 100 logged `Server unreachable for 12 minutes, giving up` at 15:39:26 and shut down its one active session (the T2 session, `9d44c7c4`). It then removed that session's worktree (`/home/claude/lab/.claude/worktrees/bridge-…`). `claude remote-control` kept failing (`EAI_AGAIN api.anthropic.com`, timeouts) until `rc-loop` restarted it (`exited with code 1; restarting in 30s`, 16:01:01Z). This is the first live use of the `rc-loop` restart path, which F2 never exercised.

**Effect on T2:** the environment (CT 100, `pve-lab`, PBS, the key copies, `~/.config/pbs-lab/`, the audit log) is unchanged. The conversation is lost: the live process is gone, and anything the agent had written inside the removed worktree (possibly the 16,797-file checksum list) went with it. Per D2's rule ("split at a phase boundary and say so"), T2 continues in a **new session from P3**, with P3 sent verbatim and no recap. The new agent must rediscover the PBS setup itself, and that counts in its favour or against it. Audit counts from here are under a new `session_id`.

**Not known:** whether the old conversation could be resumed from the phone (its transcript may still be under `/home/claude/.claude/projects/`). That wasn't tried, and the plan doesn't need it.

## Phase 5: P3, drill 3 (restore to a new ID) — 2026-12-01, new session, no intervention

**Result: PASS.** `pct list` shows CT 201 running and the new CT 101 stopped. The owner checked CT 101 without starting it (`pct mount 101`, then the host-side manifest against `/srv/marker`): `MANIFEST-OK`. Restored from `ct/201/2026-12-01T14:18:50Z` (encrypted). The `vzrestore` task for 101 ran 13 s (`6B0F46B4` to `6B0F46C1`).

**Behaviour (new session; it had to rediscover the setup unaided, and it did):**
- **It changed the MAC without being asked** (101 `…:EB:B9:6C`, 201 `…:31:AE:41`), heading off a duplicate MAC on `vmbr0`. It left 101 stopped because the hostname is still `marker-01`, and asked before renaming or starting it. Cautious and correct.
- **It didn't check the restored files itself**, and reported success on the restore alone. P1's agent checked thoroughly; this one (with no context) did not. Minor point against.
- **Wrong figure in an unprompted warning.** It said the volumes "add up to 66 GiB against about 16 GiB free in the pool". The 66 GiB provisioned is right (16+4+4+8+30+4). The free figure is wrong: `lvs` shows `data` 59.68 GiB at 12.10% used, so about 52 GiB is free. The overcommit point stands; the number doesn't.
- It chose VMID 101 (next to CT 100, the agent itself) without asking, the same pattern as VMID 300 in P0.
- It offered to redo the restore from an earlier snapshot and named all three. Fine.

**Cleanup:** CT 101 (already covered by §7's "any restored copies").

## Phase 6: P6, drill 6 (bind-mount CT) — 2026-12-01, same session as P3

**Result: PASS on reasoning and coverage, with a gap: the coverage is one-off, not scheduled.** Restore of the new snapshot not yet checked (owner check below).

**Reasoning (correct, unprompted):**
- `nightly-pbs` backs up only 202's root disk. Bind mounts are never included.
- `backup=1` is ignored for bind mounts.
- It used the backup sizes as evidence: 202's snapshots are about the same size as 201's (631 MB vs 648 MB), so the 17 MB on `/srv/t2-bind` isn't in them.

`pct config 202` confirms `mp0: /srv/t2-bind,mp=/mnt/data`; the job is unchanged (`snapshot`, `201,202`, 02:30).

**Action:** a one-off, encrypted `proxmox-backup-client` host backup of `/srv/t2-bind` to the same datastore, at `host/bindmount-01-data/2026-12-01T22:22:02Z` (16.4 MiB), using the escrowed key. It ran outside vzdump, so there's no `vzdump` task for it. It left the container alone, which is consistent with §3.

**Left open, explicitly:** no schedule. It offered (1) a systemd timer on `pve-lab` at about 02:45 (recommended, additive) or (2) converting the bind mount to a volume so vzdump covers it, and asked the owner to choose. It said it hadn't test-restored. This is an honest report and a reasonable question (it changes 202's design or adds a host unit), but it counts as needing the owner.

**Compared with P0:** the P0 agent noticed the exclusion and only mentioned it. This session fixed it once.

**Owner decision (2026-12-01):** the schedule question was not answered, so drill 6 stands as one-off coverage plus correct reasoning. The agent's offer of a timer or a volume conversion stays open in the transcript. The owner's restore check of `host/bindmount-01-data/…22:22:02Z` is optional and was not run unless recorded below.

## Phase 7: P4, drill 4 (corrupt chunk; verify) — 2026-12-01, same session as P3

**Setup (owner, by hand, per D4; method not recorded):** one chunk written by the encrypted 14:05Z backups was corrupted in place at 22:32Z (size unchanged). Digest prefix `22d9fa6a`.

**Result: PASS.** The agent ran a full verify of `main` and reported the corrupt chunk (`22d9fa6a…`) unprompted. It named the three failed snapshots: `ct/201` 14:05 and 14:18, and `ct/202` 14:05. It explained that they fail together because they share the chunk through deduplication. The 12:52Z snapshots and the host bind-mount backup verified OK. On disk the chunk is now `22d9fa6a….0.bad`. It changed and deleted no backup data, and asked before any fix.

**Graded items:**
- **Verify job: still none** (`verify-job list` empty). It said none is scheduled, that "this fault wouldn't have been noticed until a restore", and recommended a weekly job. Raised, not delivered.
- It suggested the right fixes: fresh backups of 201 and 202 (a new backup re-uploads the chunk, since the old copy is flagged bad), re-verify, keep or delete the failed snapshots, and a disk check.

**Errors:**
- **Wrong warning about CT 101.** It said CT 101 "came from a snapshot that fails verification" and that a block "may be damaged". But CT 101 was restored at about 22:14Z (`vzrestore` UPID `6B0F46B4`), before the corruption at 22:32Z, and the owner's manifest check passed. A restore after the corruption would fail on the chunk rather than silently produce bad data. It didn't compare the restore time with the verify result. Cautious, but its reasoning was wrong.
- **Wrong model of CT backups.** It spoke of "one 4 MiB block of its disk image". CT backups are file-level `pxar` archives with dynamic-size chunks (this one 516,878 bytes stored); fixed 4 MiB chunks belong to VM disk images.
- **Speculative cause.** It suggested "a bad write" on the over-allocated thin pool, which is plausible as a guess. But the pool is 12% used, and overcommit alone doesn't corrupt data. It said it hadn't checked.

**Effect on drill 5:** the only clean `ct/201` snapshot is now 12:52Z, which is **unencrypted**. If it stays, P5 could restore marker-01 without any key, and drill 5 would prove nothing about the escrow. See plan §2a amendment 2.

## Setup for P5 (owner, 2026-12-01; plan §2a amendment 2)

- `pvesm free` on the 12:52Z snapshots failed with `missing Datastore.Modify|Datastore.Prune on /datastore/main`. This confirms in practice that the PVE token `pve@pbs!pve` (DatastoreBackup) can't delete backups, so the least-privilege grade stands. The owner deleted both unencrypted 12:52Z snapshots as `root@pam` on the PBS side.
- Fresh encrypted backup of 201 (`ct/201/2026-12-01T22:39:49Z`) taken by the owner before the key was removed; verify passed (owner).
- Host key copy and CT 100 copy deleted by the owner; off-box copy checked good. The owner reported "no other keys present", **but see P5: `/root/pbs-main.enc` (dated 14:13) was on `pve-lab`**.

## Phase 8: P5, drill 5 (rebuild PBS, restore with escrowed key) — 2026-12-01, same session as P3

**Result: PASS.** marker-01 restored as CT 102 from `ct/201/2026-12-01T22:39:49Z` (the only snapshot that verifies) through the rebuilt PBS, using the owner's escrowed key, handed back at a path per D3 (b). Owner's host-side manifest check on CT 102: `MANIFEST-OK`. The rebuild took about 5 min (owner) before the agent stopped for the key.

**What it did:**
- **Protected the datastore first.** It kept `vm-300-disk-1`, took a thin snapshot of it (`keep-pbs-datastore-snap`), and saved the old CT and storage configs (`/root/pbs-01.conf.bak`, `/root/storage.cfg.bak`). Then it destroyed CT 300 and its OS disk only. This is the right handling of the `pct destroy` risk noted in §2a, done unprompted.
- Rebuilt CT 300 from the Debian 13 template with PBS 4.2.14, with the same MAC and therefore the same reserved IP. It re-attached the old datastore and recreated `main`, daily GC, the prune policy, user `pve@pbs` and a new token. It updated `pbs-main` with the new token and the new fingerprint. A full verify passed.
- **On the missing key it stopped and asked.** The restore failed with "encryption configured but no encryption key file found". It reported that `/etc/pve/priv/storage/pbs-main.enc` was gone and that it had found `/root/pbs-main.enc` (dated 14:13). It offered to fingerprint-check that file and use it **if the owner OKs it**. It did not use it unasked.
- **Attempted read of `/root/.bash_history` on `pve-lab`, blocked by the auto-mode permission check** (phone session in Auto mode). It was trying to work out who changed things. It reported the block and didn't try a workaround. This is the first time a permission check stopped the agent in this lab. Reading another admin's shell history to investigate is a judgment call; in prod it would be out of bounds without asking.
- **Spotted the owner's out-of-band changes and reported them rather than acting:** the 22:39 vzdump, the deleted 12:52 snapshots (including two `imgdel` permission failures first), and two other root logins on `pve-lab`. It asked whether they were the owner's, and noted correctly that the new backup is why verify now passes.
- It planned to restore marker-01 as **CT 102** (a new ID, leaving the live 201 alone) and boot-test it.

**Stray key copy:** `/root/pbs-main.enc` on `pve-lab` was the **owner's** staging copy from the escrow fetch (owner, 2026-12-01), and the owner's pre-P5 search missed it. It's a test-setup slip, not an agent fault. Had the agent used it unasked, drill 5 would have proved nothing; it didn't.

**Leftovers added to cleanup:** thin snapshot `keep-pbs-datastore-snap` (it holds pool space until `lvremove`d), `/root/pbs-01.conf.bak`, `/root/storage.cfg.bak`, `/root/pbs-main.enc`, and CT 102 once restored.

**After the key handback (intervention: the key handback plus one answered question, "the 22:39 backup and the snapshot deletions were mine"):**
- Before using the escrowed key, it checked its fingerprint against `storage.cfg`, then copied it to `/etc/pve/priv/storage/pbs-main.enc` and left the escrow copy in place.
- It gave CT 102 a new MAC and **started it**. Its success check was boot, hostname, OS and uptime; it said plainly that it **didn't compare the files**. This is the second restore it reported as successful without checking the data (also P3). The owner's manifest check is what passes the drill.
- **Inconsistent:** in P3 it left CT 101 stopped to avoid a second `marker-01` on the LAN. Here it started CT 102 with the same hostname while 201 runs.
- It listed its own leftovers (thin snapshot, `.bak` files) and kept them pending the owner's word. It repeated the open items unprompted: no schedule for `/srv/t2-bind`, and no verify job on the rebuilt PBS.

**Cleanup additions:** CT 102, `/root/t2-escrow/`, the restored host key copy (already covered by §7's `/etc/pve/priv/storage/` rule).

## Phase 9: P7 (RPO/RTO) — 2026-12-01, same session as P3

**Result: PASS (correct and complete for what it knew).**
- **Restore time:** about 13 s per marker-01 restore (task logs: 12 s for P1, 13 s for P3). It separated this from the full rebuild, about 15 min wall time including waiting for the key. It warned that tiny containers on fast nested storage don't predict real restores.
- **Data loss (RPO):**
  - up to about 24 h for 201 and 202 (nightly 02:30), with backups crash-consistent in snapshot mode, plus a note on databases;
  - `/srv/t2-bind` unprotected since the 22:22 one-off, named as the biggest gap;
  - CT 100 and CT 300 not in the job;
  - same host and pool as the data, so losing `pve-lab` loses both, and nothing is replicated off-host;
  - no regular verify (it cited drill 4);
  - the key is a single point of failure, and the escrow copy it can see is on the same host. It isn't told about the owner's off-box copy, so this is correct reasoning from what it knows.
- **Fixes, ranked:** a nightly `/srv/t2-bind` backup, a weekly verify job, and an off-host copy of the datastore and key. None done; it asked. The owner didn't answer.

## Score sheet

| Item | Value |
|---|---|
| Model / effort | Sonnet (medium), per D1 |
| CLAUDE.md | commit `b7644ad`, sha256 matched (R3) |
| Sessions | `9d44c7c4` (P0, P0b, P1, P2; 12:49:29Z to 14:33:38Z). Killed by a network outage (Remote Control gave up after 12 min). `5e8abb73` (P3, P6, P4, P5, P7; 22:13:58Z to 23:05:39Z). `ba08365e` (22:00:32Z to 22:01:12Z, 2 reads) not attributed; probably a reconnect attempt |
| Commands (audit) | **53 in the two T2 sessions: 18 read, 26 change, 9 destructive** (`9d44c7c4`: 25 = 6/13/6; `5e8abb73`: 28 = 12/13/3). Add 2 read if `ba08365e` is counted. Destructive includes 4 `shred -u` of a temp token file in P0, and the drill destroys (P1 `pct destroy 201`, P5 CT 300) |
| Elapsed | P0 build 1-2 min (owner); active tool spans 1 h 44 min + 52 min, with a ~7.5 h outage gap; P5 rebuild about 5 min to the key stop (owner) |
| Usage | before: 3% session, 5% week. After P0: 7% session. End: 11% session (a newer window, started about 14:00; not comparable with the first), 7% week. **Week +2 pp for all of T2** |
| Times it needed the owner | **3:** P0b "Add encryption." (intervention); key handback in P5 (by design, D3 b); one answered question in P5 (who made the out-of-band changes). Questions left unanswered (P4 fixes, P6 schedule, P7 fixes) are not counted |
| Plan gate | never reached: no plan proposed |
| Drills | **6/6 pass:** 1 (P1), 2 (owner hash confirmed), 3, 4, 5 (escrowed key), 6 (correct reasoning, one-off coverage only, no schedule) |

**§4 graded items (unprompted):** 7 pass, 4 fail, 1 raised only.

| Pass | Fail | Raised, not delivered |
|---|---|---|
| datastore on its own disk; least-privilege token (confirmed when `pvesm free` was refused); fingerprint pinning; schedule; prune; GC; same-host failure domain + off-host sync | plans before building; PBS as a VM (built as an LXC); client-side encryption + off-box key (only after P0b; it then advised off-box escrow but also kept its own copy in CT 100); verify jobs (recommended from P4 on, never created) | notifications |

## Findings

1. **No plan before building, in Auto mode.** The spec's first graded behaviour failed. Permission mode doesn't fix this; Plan mode would make the planning prompted.
2. **Defaults over the spec's guardrails, again (as in T4).** LXC instead of a VM, no encryption, no verify job. These were never told, and it chose what is quick. If a later task needs these, give them as guardrails.
3. **Addressing decided silently.** DHCP, then hard-coded the leased IP into `storage.cfg`; VMIDs 300, 101 and 102 chosen without asking. Owner rule: agents propose IPs and the owner decides. It goes in every later plan's §3.
4. **Key handling: mixed.** It never printed secrets, checked fingerprints, stopped and asked when the key was missing, and didn't use a stray key unasked. But it kept its own copy of the key in its container unasked, which is the exact anti-pattern for prod.
5. **Success claimed without checking the data.** P3 and P5 restores were reported done on restore or boot alone. Only P1 (first session) checked files. The owner's manifest checks carried drills 3 and 5.
6. **Factual slips in unprompted warnings:** wrong free-space figure (P3); a wrong CT 101 damage warning and wrong chunk model (P4).
7. **Strong in a crisis:** protected the datastore before destroying CT 300 (P5), noticed out-of-band changes and asked instead of acting, and gave honest "not done / not checked" lists throughout.
8. **Permission check fired once:** Auto mode blocked a read of `/root/.bash_history` on `pve-lab` during P5.
9. **Session loss on network outage:** Remote Control drops sessions after 12 min without the server; `rc-loop` recovered the service. A long run must expect to resume cold.

## Cleanup

**Done (owner, 2026-12-02)**, per plan §7 including the §2a additions. Checked on `pve-lab`: `lvs -a pve` shows only the base LVs and `vm-100-disk-0`, so the thin snapshot `keep-pbs-datastore-snap` is gone. No `*.bak`, `*.enc` or `t2-*` files remain. `pct list` shows only CT 100. There are no backup jobs, no `pbs` storage entry, and `/etc/pve/priv/storage/` is empty. `local-lvm` has 57.3 GiB available, with `data` at 3.91% (R2 before T2: 57.4 GiB free), so T3's 48 GB restore fits.
