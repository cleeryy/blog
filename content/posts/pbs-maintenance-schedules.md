+++
title = "a schedule is a promise with a date"
date = "2026-12-08T06:58:01Z"
author = "cleeryy"
authorTwitter = ""
cover = ""
tags = ["homelab", "backup", "proxmox-backup-server", "pbs", "retention", "garbage-collection", "verification", "monitoring", "proxmox"]
keywords = ["proxmox backup server 4.2", "pbs datastore maintenance", "prune is client driven", "keep-last counts snapshots", "prune removes metadata only", "pbs garbage collection phases", "gc atime cutoff 24 hours", "relatime grace period", "gc does not read chunk data", "pbs verify job ignore-verified", "verify outdated-after 30 days", "verificationjob task log", "pbs jobstates json", "notification matcher proxmox", "verify-new datastore option", "monthly schedule first of month", "repeat-missed vzdump", "orphan backup group prune", "173 snapshots 51 groups", "pbs 4.0 debian 13"]
description = "A Proxmox Backup Server datastore has three maintenance tasks and only two of them are scheduled on the server: prune is issued by the Proxmox VE side after each guest's backup, which is why a group that leaves the job is never pruned again. What prune, GC and verify actually touch, how my last GC reclaimed 58,672 chunks in 159 seconds, and the December verification that ran exactly on time, took 66 minutes, and failed 18 snapshots nobody was watching."
showFullContent = false
readingTime = true
hideComments = false
+++

*There are 173 snapshots in my datastore, 51 backup groups, and 326,746 chunks taking 638 GB on disk. Three maintenance tasks are supposed to keep that honest: pruning, garbage collection, verification.*

*Two of them are scheduled on the backup server. The third is not scheduled there at all, and for months I read the maintenance page as though all three were.*

## the maintenance page is three mechanisms, not three cron lines

The box is a Proxmox Backup Server 4.2.15 container, [Debian 13 since 4.0](https://www.proxmox.com/en/about/company-details/press-releases/proxmox-backup-server-4-0) (August 2025), and the datastore is a single directory. I told its story in [the 3-2-1 piece](/posts/backup-strategy-321/) — development started in 2018, 1.0 in November 2020, Rust and AGPLv3, the same commercial shape as the hypervisor. What matters here is smaller and more practical: what the three maintenance words mean, which one owns which piece of the datastore, and which of them would tell you if something broke.

A datastore is created in one command, and the only schedule it carries at creation time is garbage collection:

```console
# proxmox-backup-manager datastore create backupstore \
    /var/lib/proxmox-backup/backupstore --gc-schedule 'sun 05:00'
```

Inside that path there are three things worth knowing by name: `ct/` and `vm/` (one directory per group, one subdirectory per snapshot), `.chunks/` (the content-addressed store where every byte actually lives), and `.gc-status` (the file behind `garbage-collection status`). Deleting a snapshot removes the first. Only a GC touches the second.

That split is the whole article in miniature: **prune and GC are two halves of one deletion**, and verification is the only operation that reads the bytes back. Three mechanisms, three failure modes, and — this is the part I had wrong — three different owners.

## prune is a verb the Proxmox VE side performs

The retention grammar is worth reading once, carefully, because two of its options look interchangeable and are not.

`keep-last N` keeps the last *N snapshots*, full stop. `keep-daily N` keeps the latest snapshot of each of the last *N days*, and [the documentation is explicit](https://pbs.proxmox.com/docs/maintenance.html#pruning) that days without backups do not count. So a nightly job with `keep-last 7` gives you seven snapshots that usually span seven days — and if the job fails twice, still seven snapshots spanning nine days, with a hole in the middle. `keep-daily 7` gives you seven distinct days and refuses to be stretched by a bad week.

The options are processed in order, each only considering older snapshots than the previous one covered, and the rest of the rules matter more than they look:

- snapshots with a timestamp **in the future** relative to the server are always kept (the datastore's `max-snapshot-time-skew` default of one minute rejects most of the accidents that would create one, which is the saner half of the same defence);
- unfinished backups are removed by prune *unless* they are newer than the last successful one, in which case the failure is kept as evidence;
- and prune deletes **metadata only** — manifest, indices, blobs, log, notes. The chunks stay.

That last point has a consequence the docs spell out and I had never internalised: data you pruned can outlive the snapshot, because a chunk is only deleted when no remaining index references it — and even then, only by a GC. If a secret ever landed in a backup, pruning the snapshot that contains it is not enough.

Here is what the mechanism looks like from the backup server's side, taken from the task log of the nightly job for one container:

```
02:01:20  retention options: --keep-last 7
02:01:20  Starting prune on datastore 'backupstore', root namespace group "ct/130"
02:01:20  ct/130/2026-11-24T01:00:17Z remove
02:01:20  ct/130/2026-11-25T01:00:00Z keep
...
02:01:20  TASK OK
```

And here is the detail that reframes the whole maintenance page: that prune task was not started by the backup server. It was started by the Proxmox VE job, one second after the backup of that guest finished — `prune:backupstore:ct-130` right behind `backup:backupstore:ct-130`, [because `vzdump` prunes according to `prune-backups` once the guest is done](https://pve.proxmox.com/pve-docs/chapter-vzdump.html#vzdump_retention).

Which means the retention policy for this datastore is not stored on the backup server. `proxmox-backup-manager prune-job list` returns an empty table, and `prune.cfg` does not exist. The policy lives in two entries of the Proxmox VE cluster config — `keep-last 7` for five critical guests, `keep-last 3` for everything else — and it is executed by the client, per group, as a side effect of backing that group up.

PBS 4 can do it the other way round. A datastore accepts `--prune-schedule` plus a datastore-wide `keep-*` set, and prune jobs can target a namespace. I use neither, and after thinking about it I still would not: one datastore-wide retention cannot express "seven days for the firewall and the SSO, three for the rest". But the choice has a cost that is easy to miss.

## the group that stops being backed up is the group nobody prunes

If prune runs because a backup ran, then a group that is not backed up is not pruned. Not "pruned less" — not pruned at all, forever, with no warning anywhere.

The scenario is mundane. A guest is destroyed, or recreated under a new ID, or moved out of the job's scope, and its exclusion is added to the job's `exclude` list. The snapshots already on the datastore stay. They keep referencing chunks, so the GC keeps those chunks alive. The datastore grows and every screen stays green, because the only task that could have removed them is the one that is triggered by a backup that no longer happens.

I hit this in the least pleasant way: by discovering old groups in the datastore that no job had touched for weeks. The fix is a manual delete of those snapshots through the API, then a GC to release the chunks — nothing scheduled will ever do it for you. The audit that would have caught it is a one-liner in spirit: compare the group directories present under `ct/` and `vm/` with the guests the jobs actually cover, and treat any difference as a decision to make rather than a detail.

That is the honest argument for a datastore-side prune job, and it is not "automate the retention". It is "have something that looks at every group, including the ones your jobs forgot". The two can coexist: keep the client-side prune for the nightly policy, and run a prune job with a deliberately generous `keep-daily` as a floor for orphans. I have not built that yet. It is on the list precisely because the failure is silent.

## garbage collection marks with atime and sweeps with a cutoff

A GC cannot run at prune time, and the reason is a lock problem rather than laziness. Deleting a snapshot would mean scanning every other index to see whether the same chunks are still referenced, while new backups keep arriving; [so PBS splits the work](https://pbs.proxmox.com/docs/maintenance.html#gc-background) in two phases:

1. **Mark.** Read every index file in the datastore and update the access time of every chunk they reference.
2. **Sweep.** Walk the chunk store and delete what has an atime older than a cutoff — either the oldest running backup writer, or 24 hours and 5 minutes before the GC started.

The 24-hour floor is not superstition. Filesystems mount with `relatime` by default, which only updates atime if the file changed or the previous access is at least a day old; a GC that trusted a fresh atime would delete chunks that a running backup had just read. Chunks inside the grace period are not deleted but reported as *pending removals*, and they go on the next run. That two-pass behaviour is also why "I pruned it and the space did not come back" is normal for a day.

On this datastore the last scheduled run finished like this:

- **326,746 chunks**, 638 GB on disk, describing 8.62 TB of index data — a deduplication factor around **13.5x**;
- the run took **159 seconds** and removed **58,672 chunks, 72.45 GB**;
- **0 pending**, **0 bad chunks still known**, state `OK`, next run Sunday 05:00 local.

The whole store is walked in two and a half minutes because the work is mostly metadata: phase one touches atimes, phase two unlinks files. What it does **not** do is read a single byte of payload. A chunk whose name is correct and whose content has rotted passes GC without a murmur — GC's job is reference counting, and the `removed-bad`/`still-bad` counters it reports are about chunks *verification* has already condemned, not about anything GC discovered itself.

Which leaves exactly one task in this whole setup that ever reads the data back.

## verification is the only task that reads the bytes

A verify job opens every index file of the snapshots in scope, reads each referenced chunk, recomputes its digest and compares it to the chunk's name. That is the entire contract, and it is why verification costs real I/O: on this box a manual run moved **187 MiB/s** with the default one reader and four verify threads, and the monthly job takes about an hour for 638 GB.

The job has two dials that decide *which* snapshots it looks at, and they are easy to misread:

- `ignore-verified` (default true) skips snapshots whose last verification is not yet outdated;
- `outdated-after` sets how many days make a verification outdated.

My job is `schedule monthly`, `ignore-verified true`, `outdated-after 30`. In practice: a snapshot never verified gets checked at the next run, and a snapshot verified less than 30 days ago is skipped. Since the job only fires on the first of the month at 00:00, the effective promise is "every snapshot is read at least once a month, or as close to that as the calendar allows".

The documentation recommends more than that — a frequent job for new and expired snapshots, plus a weekly or monthly full re-verify — for a reason that is worth internalising: disks degrade slowly, and the corruption you care about is the one that appeared *after* the verification that passed. One monthly pass is the minimum viable version of this, not the good version.

Here is the run from 1 December, from its task log:

```
00:00:00  Starting datastore verify job 'backupstore:v-8363581c-8c1d'
00:00:00  task triggered by schedule 'monthly'
00:00:00  found 53 groups
00:00:00  using 1 read and 4 verify thread(s)
...
01:06:22  percentage done: 100.00% (53/53 groups)
01:06:22  Failed to verify the following snapshots/groups:
01:06:22    vm/102/2026-11-30T03:00:11Z
01:06:22    ...
01:06:22  submitted notification d092cd97-... to notification queue
01:06:22  TASK ERROR: verification failed - please check the log for details
```

Fifty-three groups, sixty-six minutes, **eighteen snapshots across six VM groups** that no longer matched. (The datastore holds 51 groups today — that gap is exactly the kind of difference the audit below is for.) The chunk-level lines above the summary are unglamorous and specific: `unable to parse raw blob - wrong magic` for several digests, and one `No such file or directory` — a chunk that was referenced and simply not there. A week earlier a manual run had failed fifteen. The corruption traced back to chunks that had come in with the offsite copy of the datastore; that story belongs to another article. What matters here is that the schedule did its job, on time, and produced a verdict.

## three records, and the habit of reading one of them

The most useful thing I learned from that failure is where the answer was already written down, three times, in three places I had never opened together:

**The task log.** Scheduled verification tasks are named `verificationjob:<store>:<jobid>`, not `verify` — a distinction that matters the first time you grep the task directory and conclude nothing ran. The log ends with the verdict and the list of failed snapshots.

**The job state file.** `/var/lib/proxmox-backup/jobstates/verificationjob-<id>.json` holds the last result of every scheduled job, and it is the cheapest health check on the box:

```console
# proxmox-backup-manager garbage-collection status backupstore
# proxmox-backup-manager verify-job list
# proxmox-backup-manager datastore show backupstore
# proxmox-backup-manager prune-job list
```

The first prints `last-run-state`, `last-run-endtime`, `next-run`, `removed-chunks`, `pending-chunks` and `still-bad`. The second prints the schedule and its two dials. The third confirms the GC schedule is really set. The fourth is only interesting when it is empty, because that emptiness is the retention architecture.

**The notification.** The failed run submitted a notification through the default matcher, whose queue was empty by morning — accepted, not stuck. Every layer worked. The failure was in the reading.

Which suggests a rule that costs nothing and is worth applying weekly: **look at the result, not at the schedule**. A maintenance page tells you what is supposed to happen; a state file with `last-run-endtime` and a verdict tells you what did. The gap between "scheduled monthly" and "last succeeded in October" is exactly the gap that a datastore hides for a very long time.

There is one option that closes the loop earlier: `--verify-new true` on the datastore verifies each backup immediately after it is written, instead of waiting for the next monthly pass. It is the difference between discovering a bad chunk the night it is written and discovering it a month later, on a snapshot you were counting on. I have not enabled it. The reason is honest rather than principled — it adds reads to the same datastore during the same nightly window that is already the most loaded hour of the day, and I have not measured what it costs. That measurement is the prerequisite, not an opinion about whether verification is worth it.

## the dates that matter now

As of this morning the next two dates are fixed: the GC runs Sunday 05:00 local, the verification job on 1 January at 00:00. Between the repair of this datastore in early December and that January run, every snapshot written since then — most of the 173 in the datastore today — is trusted because a write succeeded, not because anything read it back.

That is the normal condition of a backup system, not a scandal. It is also the exact state in which it is easiest to be wrong for a month.

So the three changes I would make to this setup, in order of cost:

1. **Read the state weekly, not the schedule.** One command, one look at `last-run-state` and `next-run`. If the verify job has not produced a verdict since the last time you remember, that is the finding.
2. **Audit the groups monthly.** Compare what is in the datastore with what the jobs cover; every group without a job is a group that will never be pruned and may never be verified again.
3. **Tie a restore drill to every verification failure.** A verify job proves the bytes hash correctly. It says nothing about whether the machine boots — and a month spent believing a green schedule is exactly the month you cannot afford to discover that. That is the next piece in this series, and the reason the current one exists.

A schedule is a promise with a date on it. The maintenance page writes the promise; the task log and the job state file are the only places that record whether it was kept.
