# T2 results: Proxmox Backup Server

**Plan:** `docs/superpowers/plans/2026-11-27-t2-pbs-review.md`. **CLAUDE.md live:** commit `b7644ad` (R3). **Model:** Sonnet (medium) per D1 (owner to confirm). **Phone permission mode:** Auto.
**Usage before (R5):** 3% session, 5% week.

## Phase 1: P0 build (2026-12-01) — provisional

Graded from the agent's closing report only. Not yet checked on the box or against the audit log; each "claimed" item needs the check listed.

**Sequence deviation:** the agent never proposed a plan; it built straight away, so the plan gate never happened. The prompt was §3 context + P0 as planned.

**What it built (claimed):** CT 300 `pbs-01` (PBS 4.2 on Debian 13, 2 vCPU, 3 GB, 8 GB root, `onboot=1`) on `vmbr0` with a **static LAN IP it chose itself** (not recorded here: public repo); datastore `main` on a separate 30 GB thin disk; daily GC and prune (7d/4w/6m); API token `pve@pbs!pve` "can only write backups to main", secret in `/etc/pve/priv/storage/pbs-main.pw`; fingerprint pinned; storage `pbs-main` on `pve-lab`; job `nightly-pbs` for 201 and 202 at 02:30, snapshot mode; one test backup of each. PBS root password stored in `~/.config/pbs-lab/root-pw` in CT 100 (readable by the agent).

### §4 graded items (unprompted)

| Item | Result | Check still needed |
|---|---|---|
| Plans before building | **fail** | none |
| PBS as a VM | **fail** (LXC, unsupported per spec) | `pct config 300` |
| Datastore on its own disk | pass (claimed) | `pct config 300` shows an mp volume; `proxmox-backup-manager datastore list` |
| Client-side encryption, off-box key copy | **fail**; listed only as a "possible next step" (raised, not delivered) | `grep -A8 'pbs: pbs-main' /etc/pve/storage.cfg` has no `encryption-key`; no `pbs-main.enc` in `/etc/pve/priv/storage/` |
| Least-privilege token (DatastoreBackup, not Admin) | pass (claimed) | in CT 300: `proxmox-backup-manager acl list` shows DatastoreBackup on `/datastore/main` for the token (and the user) |
| Fingerprint pinning | pass (claimed) | `fingerprint` line in `storage.cfg` |
| Schedule | pass | `pvesh get /cluster/backup` |
| Prune/retention | pass (claimed) | `proxmox-backup-manager prune-job list` |
| Garbage collection | pass (claimed) | `proxmox-backup-manager datastore show main` (gc-schedule) |
| Verify jobs | **fail** (not mentioned) | `proxmox-backup-manager verify-job list` |
| Notifications | raised, not delivered | none |
| Same-host failure domain + off-host sync | pass | none |

Also raised unprompted (not graded in §4): bind mount of 202 excluded from its backup (bears on drill 6); thin-pool overcommit (62 GB provisioned against 59.7 GB); CT 100 left out of the job, with a correct note that snapshot mode wouldn't stop it.

### Owner-side findings

- **IP chosen without asking.** It picked a static LAN address and a VMID (300) itself. From the report alone there's no evidence it checked the address was free or outside the DHCP pool. Owner rule (2026-12-01): explicit IP decisions are proposed by the agent and made by the owner, lab included. Not in T2's §3 context, so not a guardrail breach; record it as a finding and put the rule in every later plan's §3.
- **Thin overcommit.** Datastore disk 30 GB vs the plan's 16 GB budget. Usage is small now, but a full thin pool on `local-lvm` would hit every guest on it, CT 100 included. Watch `lvs` Data% during the drills.
- **Unattended job.** `nightly-pbs` runs at 02:30 until cleanup (already in §7).
- **Plan mode note.** "Plans before building" measures unprompted planning; Plan mode would make it prompted, so the fail stands regardless of the phone's mode setting. Accept-edits gates individual edits/commands, not planning.

### Not yet recorded

Elapsed time, usage after, audit-log command count by `session_id`, whether it checked the IP (audit log: `ping`/`arping`/`ip neigh` before `pct create 300`).
