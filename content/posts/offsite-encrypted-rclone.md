+++
title = "what the 06:00 job actually copies"
date = "2026-12-15T07:05:00Z"
author = "cleeryy"
authorTwitter = ""
cover = ""
tags = ["homelab", "backup", "rclone", "crypt", "offsite", "google-drive", "cron", "flock", "proxmox-backup-server", "encryption"]
keywords = ["rclone crypt", "rclone sync google drive", "rclone cron flock", "flock -n silent skip", "rclone duplicate object destination", "rclone fast-list memory", "rclone 1.60.1 debian 13", "rclone 1.76.1", "rclone history nick craig-wood", "crypt 64 kib chunk xsalsa20 poly1305", "eme filename encryption base32", "scrypt password2 salt", "rclone config obscured not encrypted", "rclone trash 790 gib", "google drive 750 gb upload limit", "rclone sync deletes destination", "tmp_didx transient file", "pbs datastore mirror consistency", "rclone cryptcheck", "rclone dedupe"]
description = "At 06:00:01 cron starts an rclone sync of the backup datastore to an encrypted Drive folder; this morning the session closed at 07:01:26. Between the two: 356,965 chunk files, a crypt layer that hides contents and names but not sizes or tree shape, four failed mornings out of twenty-two, and a lock that has never yet had to refuse anything. What the offsite job copies, what it cannot promise, and the numbers that make the gap concrete."
showFullContent = false
readingTime = true
hideComments = false
+++

*At 06:00:01 this morning, cron on the backup server started an rclone sync from the Proxmox Backup Server datastore to an encrypted folder on Google Drive. The cron session closed at 07:01:26 — sixty-one minutes later.*

*On one side: 638 GiB in 356,965 files. On the other: 631.019 GiB in 352,780 objects, read back a few minutes ago. Between the two, one line in `/etc/cron.d`, a text config with a password in obscured form, and a log file with four bad mornings in three weeks.*

*The question here is not whether my backup is good. It is narrower: what does this particular job copy, and what does it ask me to take on trust?*

## the line, and the three verbs in it

```cron
0 6 * * * root flock -n /var/lock/rclone-pbs.lock \
  rclone sync /var/lib/proxmox-backup/backupstore gdrive-crypt:backupstore \
  --transfers 8 --fast-list --log-file /var/log/rclone-pbs.log
```

Read left to right, it is a lock, a mirror, and a log.

`flock -n` opens a lock file and runs the command under an exclusive lock; if another process already holds it, flock fails at once with status 1 and rclone never starts. `rclone sync` makes the destination identical to the source: files that no longer exist on the left will be deleted on the right, with the caveat that [deletions are skipped entirely if any read error occurred](https://rclone.org/commands/rclone_sync/). `--transfers 8` keeps up to eight files in flight. `--fast-list` builds one recursive listing instead of walking the tree directory by directory — the docs note it "uses more memory but fewer transactions", and with 352,000 remote objects the listing is the expensive part.

What the line does not mention is a snapshot, a backup group, or a job. Those exist — a PBS datastore is a directory of groups, each group a set of timestamped snapshot directories, each referencing content-addressed chunks under `.chunks/` — but rclone sees none of it. It sees a filesystem, 356,965 files, and it copies them one at a time in whatever order its walk produces.

That single fact explains every oddity below.

## the tool that carries it

rclone began on 18 November 2012 as a program called *swiftsync*, written by Nick Craig-Wood [to learn Go](https://forum.rclone.org/t/rclone-is-10-years-old-today/34185) just after Go 1.0, and to exercise an OpenStack Swift library he was building for work. The [first commit](https://github.com/rclone/rclone/commit/e9ae4f89a44b1cac8e83ede1572f15dace692c67) contains `swiftsync.go`; the name rclone appears in June 2013, version 1.00 landed on 3 July 2014 with three backends (swift, drive, s3), and the project is [MIT-licensed and written in Go](https://en.wikipedia.org/wiki/Rclone). The MIT licence is not a detail: [Craig-Wood notes](https://www.craig-wood.com/nick/articles/rclone-and-go-2018/) that it is why rclone ends up bundled inside things like Synology's NAS firmware. Ten years in, the [anniversary post](https://forum.rclone.org/t/rclone-is-10-years-old-today/34185) counted 50 backends and 80 commands; the current release is [1.76.1, dated 9 December 2026](https://rclone.org/changelog/).

Its shape matters more than its age. Everything in rclone is a *remote*, and some remotes wrap others: `alias`, `chunker`, `union`, and `crypt`, which arrived in v1.33. The `crypt` remote does not talk to any storage system — it encrypts and decrypts on the way in and out, in front of another remote. Mine is two stanzas:

```ini
[gdrive]
type = drive
scope = drive

[gdrive-crypt]
type = crypt
remote = gdrive:/pbs-offsite
```

That is the whole architecture of the offsite copy: a provider client and an encryption overlay, with the encryption key staying on my host. Google Drive stores objects; it never sees a chunk of PBS data or a snapshot name in readable form.

Two honest caveats on the ecosystem. First, the Debian package lags far behind: this container runs **1.60.1+dfsg-4** from Debian 13, and v1.60.1 was [released on 17 November 2022](https://rclone.org/changelog/) — sixteen minor releases and four years before current upstream. That is the normal trade: a signed distro package maintained by someone else, against a single static binary from upstream with every fix since 2022. (My config already carries its own OAuth `client_id`, which the [Drive docs](https://rclone.org/drive/) now strongly recommend since rclone's shared one is being retired during 2026.) Second, rclone is a sharp CLI by design: `sync` deletes, duplicate objects are explicitly [not handled](https://rclone.org/commands/rclone_sync/), and secrets in the config are merely obscured. None of that is a flaw for a tool that has to span sixty-odd storage APIs; all of it has to be read before putting it in cron. On the other side of the ledger: one static binary on every OS I care about, dozens of backends behind a single command vocabulary, and a documented on-disk format — a restore needs a copy of rclone and the passphrase, not my notes.

## what crypt hides, and what it does not

[crypt's documentation](https://rclone.org/crypt/) is unusually explicit, so this part can be stated without hand-waving. File contents are encrypted in 64 KiB chunks, each in NaCl SecretBox (XSalsa20 with Poly1305 for authentication), with a 32-byte file header and a random nonce per block. On a 1 MiB file the overhead is 0.03%. File and directory names are encrypted segment by segment with EME (AES-256), padded to 16 bytes and written in a modified lower-case base32 without padding. Encryption is deterministic for names on purpose: the same name must encrypt to the same string or rclone could not find it again. So the folder on Drive is a tree of `k3x2...` directories containing `7q...` files ending in `.bin`.

What is *not* hidden is just as documented. rclone does not encrypt file length — "this can be calculated within 16 bytes" — nor modification time, "used for syncing". Directory names are encrypted by default (my config overrides nothing, so default it is), and the count of files and their nesting remains fully visible. Someone with access to the Drive account learns that 352,780 objects exist in a certain tree shape, roughly how large each is, and when each changed. They do not learn contents or names. For a backup datastore this is a reasonable bargain, and it is worth saying out loud rather than describing the remote as "encrypted" full stop.

The key material comes from scrypt (N=16384, r=8, p=1) over my password — with an optional salt, `password2`. The docs are direct about it: "For full protection against this you should always use a salt", and without one rclone falls back to an internal salt. My remote has only `password`. That is a real weakness rather than a stylistic point: the same password from another install would derive the same keys, and an attacker who obtained the config has exactly the offline dictionary attack scrypt is meant to slow down. Adding `password2` now would not retrofit anything — the salt is part of the key derivation, so it means re-uploading everything with the new key.

And "obscured" in the config is precisely that: rclone stores the password encrypted with AES-CTR under a [static key shared by all versions](https://rclone.org/crypt/), so anyone holding `rclone.conf` holds the actual key. The live file is mode 600 and root-owned, so I had treated the matter as closed — until I looked and found a second, older copy of the config in root's home directory at mode 644. It differs from the live one (older token, older password perhaps), but both contain an OAuth token and the obscured crypt password. That is the kind of finding that only shows up when you actually list the directory instead of remembering it. rclone's answer is configuration encryption; the cheap first step is deleting the stale copy.

## the source is a moving tree

Here is the sequence from the morning of Saturday 13 December, straight from the log and the datastore:

- 06:00:01 — cron starts the sync.
- 06:04:22 — rclone begins emitting its usual duplicate-object notices.
- 06:04:39 — last notice of that pass.
- 06:06:10 — two read errors: `ct/561/2026-12-13T05:00:38Z/catalog.pcat1.tmp_didx` and `.../root.pxar.tmp_didx`: no such file or directory. (PBS snapshot names carry UTC: `05:00:38Z` is 06:00:38 here.)
- 07:07:24 — "Attempt 1/3 failed with 2 errors"; "not deleting files as there were IO errors".
- 10:34:52 — "Attempt 2/3 succeeded".

The directory of that snapshot, listed this morning, is unambiguous: its files (`catalog.pcat1.didx`, `root.pxar.didx`, `index.json.blob`) were last written at **06:04–06:05 local time**. A backup of container 561 was finishing while the sync walked by. PBS writes chunk data and the archive index as it goes, and names the index with a `.tmp_` prefix until the snapshot is sealed; rclone saw the temporary names, and two minutes later they were gone.

The result was four and a half hours of retry, not a failed backup: rclone's high-level retry (three attempts by default) re-ran the whole pass, and the second attempt read a quiet tree. The same thing happened on 4 December (container 2090, attempt 1 failed at 08:40:00, attempt 2 succeeded at 11:01:40) and on 24 November (VM 301 index blobs, failed 08:37:46, succeeded 08:49:30). The log doesn't record start times — that is a missing `-v` — but the failures always land about five or six minutes after 06:00, which is exactly when a tree being written produces files that exist and then don't.

Retrying fixes the transient case. It does not fix the ordering problem underneath, which is the part I had not thought through before reading that log. A chunk store is only meaningful in units of a snapshot: an index that lists chunks. `sync` copies files in tree order, chunks and index interleaved with no knowledge of which snapshot needs which chunk. On a mirror that stays a mirror of a mostly-stable tree, this is tolerable. On a chunk store, it allows a precise bad state: an index copied on the morning its chunks are still being written, and the local snapshot pruned by retention before the next pass copies the rest. The remote would then hold a snapshot directory pointing at chunks that never crossed the wire.

I have not caught that state in my own store — the 13 December failure aborted before copying that snapshot — but I can't rule it out from the log either, because nothing checks the pair. The November chunk trouble in [the maintenance article](/posts/pbs-maintenance-schedules/) came through the offsite path, which is what a mirror does: it propagates a bad copy as faithfully as a good one.

If I wanted a consistent copy rather than a faithful walk, the options are not exotic. Take the copy at a moment when nothing writes — after the backup window actually ends, not at a fixed hour that assumes it ended. Copy only completed snapshot directories (`incomplete` markers and `.tmp_` files can be excluded, though the window is still not atomic). Or move to PBS's own sync jobs, which push groups to a remote PBS instance through the API with knowledge of namespaces and snapshots; the price is a second PBS.

## four mornings out of twenty-two

The log file covers 24 November to 15 December: twenty-two runs. Four of them had something to say.

Three were the moving-tree aborts described above, each ending in "Attempt 2/3 succeeded". The fourth is the one I would have missed entirely.

```
2026/12/02 07:06:03 Failed to create file system for "gdrive-crypt:backupstore":
  failed to make remote "gdrive:/pbs-offsite" to wrap: couldn't find root directory ID:
  Get "https://www.googleapis.com/drive/v3/files/root?alt=json&...": couldn't fetch token -
  maybe it has expired? - refresh with "rclone config reconnect gdrive:":
  Post "https://oauth2.googleapis.com/token": dial tcp: lookup oauth2.googleapis.com:
  read udp ...: i/o timeout
```

One line, at 07:06:03, and nothing else that day. The OAuth token needed a refresh, the DNS lookup for `oauth2.googleapis.com` timed out, and rclone could not even open the remote. There is no "Attempt 1/3" here, because there was nothing to retry: the failure happens before any transfer logic. That day the offsite copy simply did not advance.

It was silent, and the mechanism for silence is structural. The command sends everything to `--log-file`; cron therefore has no output to mail — and this box does have postfix and a root `.forward` pointing at Proxmox's mail forwarder, so the mail path exists but never gets anything to send. Searching the container for anything else that mentions rclone returns exactly one file: the cron entry itself. No logcheck rule, no wrapper, no probe on the remote. The worst failure mode already happened once and only the log knows.

There is a second ceiling worth writing down because it is arithmetic, not opinion: Google documents a **750 GB per 24 hours** upload-and-copy limit per user ([Google Workspace admin help](https://support.google.com/a/answer/172541), [Drive API quotas](https://developers.google.com/workspace/drive/api/guides/limits)), and only the first file that crosses it completes. The offsite copy measured this morning is 677.5 GB of ciphertext, so a from-scratch re-upload fits under the cap — with about 72 GB to spare, before the trash and before any retried object. That is not a comfortable margin for a re-seed. rclone has `--drive-stop-on-upload-limit` to make the limit fatal rather than a retry storm; this version supports the flag, and my cron line does not use it.

## one run at a time

Why the lock, given that no run has lasted a day yet? Two reasons, one of them in the documentation and one visible in my own log.

The documented one: Google Drive allows two objects with the same name in a directory, and concurrent operations against the same destination are a [known way to create them](https://forum.rclone.org/t/rclone-making-dupes-on-google-drive/12448). The reply in that thread is worth quoting because it describes this exact setup: duplicates happen "very commonly if you run several operations on the same destination at the same time… That should be avoidable by making sure that jobs don't run concurrently to the same location… The most stable transfer should be a simple sequential series of move/copy/sync operations — while not using fast-list". `rclone sync` does not handle duplicate objects; `rclone dedupe` is a separate manual command.

The visible one: every morning the log prints six lines like these, unchanged for weeks.

```
NOTICE: .chunks/c2d0: Duplicate directory found in destination - ignoring
NOTICE: .chunks/3e79/3e79fa75...: Duplicate object found in destination - ignoring
```

One duplicate directory and five duplicate objects, the same six names since at least 28 November, five or six per run. Sync notices them and ignores them. I don't know when or how they appeared — the log does not go back far enough — and the trouble with that sentence is that the recipe for them is exactly the one the lock file is meant to prevent. Six permanent lines in a log are a cheaper lesson than discovering it during a restore.

So `flock -n` is insurance, and here is its precise behaviour: non-blocking, so a second invocation exits immediately with status 1, and because rclone never starts, **the refused run leaves no line in `/var/log/rclone-pbs.log`**. A skipped sync is invisible by design. In the twenty-two runs I read, the longest ended at 11:02 — the lock has never actually had to refuse anything; it exists for the day a retry storm or a saturated uplink pushes one run past 06:00 the following morning. `flock` also releases the lock on process exit, so the lock file sitting at `/var/lock/rclone-pbs.lock` between runs is normal, not a leftover to clean.

One more property of that cron line: there is no `--max-delete`. If the source tree were ever to appear mostly empty — a mount missing, a datastore not yet mounted after a reboot, an operator error with `pct` — `sync` would faithfully delete the remote to match, and only the read-error guard stands in the way. A delete cap is one flag and it caps the blast radius, not the mirror's correctness.

## seventy-nine gigabytes in the trash

`rclone about gdrive:` reports the account this morning:

```
Total:   5 TiB
Used:    1.536 TiB
Free:    3.462 TiB
Trashed: 790.109 GiB
Other:   2.112 GiB
```

The live offsite copy is 631.019 GiB. The trash is larger. The mechanism is a default: rclone's Drive backend has `--drive-use-trash` defaulting to true, so every file that `sync` removes on the remote — snapshots that PBS pruned locally after retention — goes to Drive's trash rather than being deleted. Google keeps a file there for 30 days, and [items in the trash still count against storage](https://support.google.com/drive/answer/14933051) until they are deleted for good.

So retention and quota are out of phase by a month: pruning a snapshot locally frees nothing on the remote until its trashed chunks expire. That is where 790 GiB sits this morning — more than the size of the live copy itself. It also means the trash is a 30-day undo buffer for the most dangerous class of mistake, a sync that deletes what it shouldn't. Setting `--drive-use-trash=false` would make the accounting crisp and remove that buffer; keeping it means the quota conversation only becomes urgent during a bulk prune. I have changed neither, and now that the number is written down it is easier to see which trade I actually want.

## what the copy can promise

Put the pieces together and the job's guarantee is narrow and useful. One attempt each morning, eight files at a time, it copies whatever files in the datastore were readable during a walk that took an hour this morning and up to five hours when it had to retry. The result is encrypted in a way that keeps contents and names from the provider while revealing counts, tree shape, approximate sizes and change times. It will not delete from the remote if a read failed, it will not run twice at once, and it will not tell me when it fails — on 2 December it did not, and nothing else did either.

What it does not promise: a consistent point in time, a verified remote, or that the snapshots it mirrored are complete. Verification of the remote is a separate tool and a separate cost: [`rclone check` can't verify crypt content properly](https://rclone.org/crypt/) — the docs point to `rclone cryptcheck`, which reads the remote and compares hashes. Reading 631 GiB back for a check is exactly the kind of number that makes the practice rare; I have never run it on this remote. PBS verify only ever covered the local datastore.

Here is the list I would work through, cheapest first, none of it done yet: a dead-man switch on the run (a success marker plus a probe that complains when the marker is old) because silence is the failure mode that already bit; `--max-delete` on the sync as a blast-radius fuse; deleting the stale 644 config copy and encrypting the remaining one; moving the start time off the window where a backup can still be finishing, or excluding `.tmp_` files so a finishing snapshot sorts itself out; `password2` at the next full re-upload, since salts can't be added in place; and finally a decision on the 30-day trash, whichever way it goes.

None of that changes what the job is: a mirror of files with a delay, running on trust. The sixty-one minutes from 06:00:01 to 07:01:26 are a measurement of how long it takes to copy a tree of files that happened to be readable. Whether the tree was consistent, whether the remote can be read back, whether it would have restored anything — those are claims about a different thing, and they are only settled by reading it back.
