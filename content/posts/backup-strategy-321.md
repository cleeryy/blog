+++
title = "the 3-2-1 rule counts copies, not recoveries"
date = "2026-12-04T06:53:39Z"
author = "cleeryy"
authorTwitter = ""
cover = ""
tags = ["homelab", "backup", "disaster-recovery", "proxmox", "proxmox-backup-server", "rclone", "deduplication", "ransomware"]
keywords = ["3-2-1 backup rule origin", "peter krogh dam book", "us-cert data backup options 2012", "3-2-1-1-0 rule", "veeam 3-2-1-1-0", "ncsc ransomware-resistant backups", "proxmox backup server history rust", "pbs chunk store deduplication", "proxmox-backup-manager garbage collection", "verify job pbs", "prune-backups keep-last", "rclone sync deletes destination", "rclone crypt gdrive", "flock cron backup", "restore test homelab", "failure domain backup", "offsite is not offline", "immutable backup target", "deduplication corruption blast radius", "56 guests 51 backed up"]
description = "The 3-2-1 rule is fifteen years old, was written by a photographer, and measures copies rather than recoveries. Counted honestly on my own cluster: 56 guests, 51 in scope, 170 snapshots, 324,310 chunks taking 567 GB on disk for 8.74 TB of logical data — a 15.4x dedup factor, and a rule that scores full marks while the part that matters is missing. Where each copy physically lives, why rclone sync is a mirror and not a second opinion, and the five guests I deliberately leave out."
showFullContent = false
readingTime = true
hideComments = false
+++

*There are 56 guests in my cluster. Fifty-one of them are covered by a backup job, spread across 170 snapshots that occupy 567 GB on disk while representing 8.74 TB of logical data. Three copies, two devices, one offsite: on paper, full marks.*

*On the version of the rule that people started writing after ransomware, I score about half. And the half I'm missing is the half that decides whether any of this works on the day it matters.*

## a photographer's rule, written before it met your nas

The most repeated sentence in backups has an origin that surprises almost everyone who repeats it: it comes from photography, not from systems administration.

Peter Krogh, a working photographer, set out the rule while writing *The DAM Book: Digital Asset Management for Photographers* — [he dates the coining to the first edition](https://www.backupwrapup.com/peter-krogh-who-coined-the-3-2-1-rule-on-our-podcast/), in 2005, and the canonical citation points at page 207 of the second edition, published by O'Reilly in 2009. His problem was specific and urgent: a decade of RAW files, and for the new work no negative in a drawer anywhere. He did not invent three copies and an offsite location; he compressed what photographers were already doing into something checkable in one sentence.

The rule got its government citation in a US-CERT paper, [*Data Backup Options*](https://www.cisa.gov/sites/default/files/publications/data_backup_options.pdf), written in 2012 by Paul Ruggiero and Matthew Heckathorn for Carnegie Mellon. It restates the rule and cites Krogh directly — three copies, two media types, one offsite — and the purpose clause in that restatement is worth keeping: two media types exist "to protect against different types of hazards."

That clause is where the rule is smarter than its reputation, and where most of the arguments about it go wrong.

What the rule does well is what made it survive: it is technology-agnostic, it fits on a sticky note, and it forces a person to say out loud where their copies are. What it does not do is say anything about whether a copy can be reached, modified or deleted by the same thing that destroyed the original. It counts. It does not test.

## what each number is actually standing in for

Read literally, "three copies on two media, one offsite" is a recipe for buying an external drive. Read as intent, it is a statement about independent failure domains, and the numbers are proxies that have aged unevenly.

**Three** is arithmetic. If one copy is a coin flip, three independent ones are not — but the word doing the work is *independent*, which the rule never says. Three copies on the same thin pool are one copy with paperwork.

**Two media types** was a good proxy in 2009 because media genuinely failed differently: tape stretched, optical delaminated, spinning disks developed bad sectors. In 2026, two SATA SSDs in the same chassis share a power supply, a controller, firmware, a filesystem implementation and a human with `rm`. They are different devices and the same failure mode. The letter of the rule is satisfied; the hazard diversity it was written for is not.

**One offsite** is the only one of the three that survives a fire, a theft, a flood, or a landlord. It is also the only one that is expensive, and therefore the one most often faked with a cloud folder that syncs.

The honest reading, then: the numbers are a checklist for *how many different ways this can break*, and the checklist is only as good as the independence you actually built. Two disks in one machine cover disk failure and nothing else. One machine plus one cloud account covers disk and site — and leaves the account as a single point of compromise for both, which is the next section.

## the addendum: 3-2-1-1-0

Between 2020 and 2024, the rule grew two digits, and both came from watching what actually broke.

Veeam's version — 3-2-1-1-0 — adds one copy that is offline, air-gapped or immutable, and zero errors on recovery verification. [The formulation was popularised in a Veeam community write-up](https://community.veeam.com/blogs-and-podcasts-57/3-2-1-1-0-golden-backup-rule-569) in February 2021 and then folded into [Veeam's own best-practice guide](https://bp.veeam.com/vbr/1_Assessment/A_Infra_Overview/infra_overview.html), which is a fair reminder that vendor documentation is also how an industry converges on vocabulary.

The reasoning behind the extra "1" is not theoretical. Sophos commissioned Vanson Bourne to survey 2,974 IT and security professionals whose organisations had been hit by ransomware in the previous year, and [published the results in 2024](https://www.sophos.com/en-us/blog/the-impact-of-compromised-backups-on-ransomware-outcomes): **94% said the attackers attempted to compromise their backups, and 57% of those attempts succeeded.** When backups were compromised, victims were almost twice as likely to pay and reported recovery costs roughly eight times higher.

That is enterprise data, and my house is not a named target. The shape of the failure is what transfers, not the frequency: one credential that can write to every copy means every copy is one command from gone. Independence in the 3-2-1 sense — different media, different site — does not help against an attacker who holds the credentials for all of them.

The UK's National Cyber Security Centre published [its own principles for ransomware-resistant backups](https://www.ncsc.gov.uk/collection/ransomware-resistant-backups) in November 2024, and they are notably not framed as a counting rule at all. Six principles, and the first one is *make it possible to isolate your backup solution*, with the explicit note that backup data on premises or in the cloud "won't be resistant to ransomware attacks by default." The others are equally unromantic: keep it patched, make it resilient to destructive actions, make sure you can restore an *earlier* version even if later ones are corrupted, manage keys properly, and alert on significant changes or privileged actions.

Not one of those six is about how many copies you have. That is the whole argument of this article in a single observation: the mature guidance abandoned counting and moved to properties.

## a chunk store is a different animal

The primary backup target in my lab is Proxmox Backup Server, which is worth understanding as a product before trusting it with the count.

Development started in October 2018, [per the project's own release history](https://pbs.proxmox.com/wiki/Roadmap), for a concrete reason: `vzdump`, the backup tool built into Proxmox VE, only produced full backups. For a cluster with a few hundred gigabytes per guest, a week of retention was a disk budget problem, not a policy problem. The first public beta arrived in July 2020, a second beta ISO in October, and version 1.0 on 11 November 2020. The whole stack is written in Rust, it is AGPLv3, and Proxmox sells subscriptions for the enterprise repository — the same commercial shape as their hypervisor, which means the free path works but sits on the community repo.

Architecturally it is a content-addressed chunk store with deduplication per datastore. Block devices are split into fixed-size chunks, filesystems into variable-sized ones, and identical chunks are stored once. A backup is then an index — a list of chunk digests — rather than a copy of the disk. That is what makes seven daily snapshots affordable.

The trade-offs are real and specific. Deduplication means chunks are a **shared dependency**: one corrupted chunk can be referenced by many snapshots at once, so a bad block is not a localised wound. Growth is not free either — deleting a snapshot does not free space until garbage collection runs, and GC is a scheduled phase, not an automatic consequence. And prune policy lives inside the *job*, not on the datastore, which is how a guest that leaves a job leaves its old archives behind forever: nothing is left to prune them.

The install here runs 4.2.14 on a container with 4 cores and 8 GB of RAM.

## what is in my datastore, counted

Rather than describe the policy, here is the inventory I pulled this morning.

- **56 guests** in the cluster: 43 containers and 13 virtual machines.
- **51 in scope.** Five are excluded on purpose, discussed later.
- **170 snapshots** in the datastore, under two jobs: five critical guests at 02:00 with `keep-last 7` (SSO, bastion, DNS, proxy, firewall), and everything else at 04:00 with `keep-last 3`.
- **324,310 chunks** occupying **567 GB** on disk, referencing **8.74 TB** of logical data — a deduplication factor around **15.4x**.
- **Garbage collection** weekly, Sunday 05:00. Last run: `OK`, 34 seconds. It removed **6 bad chunks** and reclaimed 106.5 GB.
- **Verification** monthly, skipping chunks verified in the last 30 days.

The GC line is the one I would frame. Six bad chunks is not a hypothetical: those are pieces of deduplicated data that failed verification and were dropped, and every snapshot referencing them lost the corresponding bytes. PBS handled it correctly — the cleanup is exactly what the mechanism is for — but it is a reminder that a chunk store's failure mode is *shared*, and that "the job said OK" and "the data is intact" are two different sentences.

The commands behind those numbers, if you want the same inventory:

```console
$ proxmox-backup-manager garbage-collection status backupstore
$ proxmox-backup-manager verify-job list
$ proxmox-backup-manager datastore list
```

The first is the one that matters most, because it reports `last-run-state`, `still-bad` and the pending byte count. A datastore with a healthy job history and a stalled GC looks perfectly fine from the Proxmox UI.

## where the three copies actually live

This is the part I had to verify rather than remember, and it changed what I thought about my own setup.

I assumed the backup server was sitting on the same thin pool as the guests it protects. It is not. `vgs` on the hypervisor shows two volume groups on two physical devices: `pve` on `/dev/sda3`, 2.72 TB, holding the thin pool where the live guest volumes live; and `vd1` on `/dev/sdb`, 1.64 TB, holding the backup server's own thousand-gigabyte volume and one other container.

So the map is:

1. **The live volumes** — thin pool on `sda3`.
2. **The chunk store** — thin pool on `sdb`, same chassis, same power supply, same host.
3. **The offsite copy** — an `rclone` crypt remote on Google Drive.

Score it honestly. Three copies: yes. Two media: two distinct physical devices with different volume groups — true for disk failure, false for host failure, power, theft or a bad `pvecm` afternoon. One offsite: yes, and encrypted on the remote. On the letter of 3-2-1, that is a pass, and I would rather have it than not.

Now score the addendum. One offline or immutable copy: **no.** Nothing in this chain is unreachable — the backup server is on the network, and the cloud copy is writable by credentials that live on that same backup server. Zero errors on recovery verification: **partial.** Verification is monthly and mechanical; the last time I actually booted a restored guest was in September. A verify job proves the chunks hash correctly. It does not prove the machine comes up.

That gap — between "the bytes are intact" and "the service runs" — is where the next section lives.

## the mirror that obeys you

The offsite step is a single cron line on the backup server:

```console
0 6 * * * root flock -n /var/lock/rclone-pbs.lock \
  rclone sync /var/lib/proxmox-backup/backupstore gdrive-crypt:backupstore \
  --transfers 8 --fast-list --log-file /var/log/rclone-pbs.log
```

Three things in that line deserve attention, and all three are design decisions I made and then stopped thinking about.

**It is `sync`, not `copy`.** `rclone sync` makes the destination identical to the source, which includes deleting remote files that no longer exist locally. That is exactly right for a mirror and exactly wrong for a backup: if the local datastore loses a snapshot — to a bad GC, an operator mistake, ransomware, a filesystem that eats a directory — the next sync deletes the good remote copy too. The offsite copy is not a second opinion. It is the same opinion, delivered later.

**It runs from the machine it protects.** The remote credentials live on the backup server. An attacker who owns that box owns the source and the credentials to the destination, which is the precise configuration the NCSC's first principle is written against.

**It is slow enough that the word "offsite" needs a timestamp.** This morning's run started at 06:00. At eight, the log's last entry was 06:35 and the process was still alive, with only duplicate-object notices to show for it — a pass over 567 GB that takes hours. The recovery point objective of the offsite copy is therefore not 06:00. It is "some time after the sync finishes", and the window where the offsite copy is a day stale is the window in which a disaster is most likely to be inconvenient.

None of this makes the copy worthless. It sits in a different failure domain from my house, encrypted with a key that is not at Google, and it would survive every scenario that destroys a chassis. What it does not survive is a mistake made by the only machine allowed to write to it — and that is a category of failure that the number "1" in 3-2-1 does not distinguish from any other.

## what I excluded, and what that does to the count

Five guests are deliberately outside every job: a game server at 503 GiB, the photo library at 504 GiB, the backup server itself, and two powered-off experiments. The backup server is self-evident, and the experiments stopped mattering when they stopped running. The other two are the interesting ones.

The game server is a trade I would make again, though it is a trade and not a principle: 503 GiB of game data, against a backup budget that would roughly double to absorb it. The photo library is the one that deserves more scrutiny than it gets. It lives on the NAS, outside the PBS job, and the offsite sync carries the backup datastore and nothing else — so the photos are not in this count at all.

That is the deepest limitation of a counting rule, and it is not a technicality: **3-2-1 counts what you enrolled.** Data you excluded is not "0-0-0" and flagged red, it is simply absent from the arithmetic, and the arithmetic still returns a pass. Every exclusion quietly shrinks the set the rule is protecting while leaving the score intact.

Which is why the exclusion list is the first thing I would audit in any setup, mine included. Not the retention, not the schedule — the list of things that are not in it.

## use it as questions, not as a score

The rule is a bad scorecard and a good opening question, and the difference is small enough to be worth stating plainly. Five questions, in the order that matters:

1. **What failure am I insuring against?** Disk, host, site, deletion, encryption. Each one has a different answer, and the answer that covers disk is usually not the answer that covers deletion.
2. **Do the copies share a failure domain I have not named?** Same power supply, same hypervisor, same filesystem, same credential, same human. Most of those are invisible in a diagram.
3. **Can one command delete all of them?** If yes, the copies are replicas, not backups.
4. **When did I last restore, and what did I write down?** Not verify. Restore. A verify job is a hash check; a boot is evidence.
5. **What is not in the count?** The exclusions, the laptop, the phone photos, the thing you moved last month and forgot.

The ladder I would build in, cheapest first, is roughly the inverse of the rule's emphasis: a **tested restore** above everything, then **independence** of the copies, then **verification** running on a schedule, then **offsite**, and only then the count of media. 3-2-1 starts at the bottom of that ladder, which is why it is easy to satisfy and easy to outgrow.

For this lab, the concrete list is short and unglamorous. Move the offsite step from `sync` to `copy` with a versioned `--backup-dir`, so a deletion cannot propagate. Move the offsite job off the machine it protects, or run it pull-side from another host. Put a restore drill on the calendar with a date, not an intention, and boot something. And re-read the exclusion list, starting with the photos.

None of that is a new digit in the rule. It is the work the digit was standing in for — and the reason the rule is still worth saying out loud is that it forces the conversation to start. It is just not where the conversation should end.
