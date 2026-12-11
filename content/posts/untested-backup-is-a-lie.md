+++
title = "a backup is a claim, a restore is a measurement"
date = "2026-12-11T07:02:00Z"
author = "cleeryy"
authorTwitter = ""
cover = ""
tags = ["homelab", "backup", "restore", "proxmox-backup-server", "pbs", "proxmox", "lxc", "drills", "rto"]
keywords = ["restore test homelab", "untested backup", "pct restore from pbs", "restore to isolated vmid", "duplicate mac address restore", "pct restore unique option", "proxmox guest identity", "pve 9.3 guest uid", "allow-identity-mismatch", "pxar archive restore", "proxmox backup server 4.2", "rto vs rpo", "file restore task timeout", "gitlab 2017 database outage", "backup verification vs restore", "restore drill record", "pct destroy purge backup job", "isolated restore no network"]
description = "This morning a 2.9 GB container snapshot came back from Proxmox Backup Server in 39 seconds, booted without a network interface, and matched production on a configuration checksum. The restore was the easy part: the archive also carried the production MAC address, the production IP and the production VLAN tag, and the file-level restore path in the same cluster had already failed once with a timeout. What a drill proves, what it does not, and how to run one without touching production."
showFullContent = false
readingTime = true
hideComments = false
+++

*At 08:02 this morning I restored last night's snapshot of the DNS container into a throwaway ID on the other node, started it with no network interface, compared a configuration checksum against the copy in production, and destroyed it. From the `pct restore` command to a clean `pct destroy`, 39 seconds.*

*The interesting part is not the 39 seconds. It is what the archive brought with it: the production MAC address, the production IP, and the production VLAN tag — all three, in the same container configuration, waiting to be started.*

## one green check is five different claims

A backup job that reports `TASK OK` says one thing: an archive was written and indexed on the datastore. A verify job that reports `OK` says another: every chunk referenced by the indexes still hashes to its own name. Neither of them says that the archive reconstructs into a filesystem, that the filesystem boots, or that the service inside it comes up with the data it expects.

Those are separate claims, checked by separate mechanisms, and they fail separately.

The canonical example is still GitLab's database incident of 31 January 2017. An engineer repairing a broken replica removed the data directory on the primary instead of the secondary. When the team reached for backups, [the postmortem's own summary](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/) is blunt: of five backup and replication techniques in place, none was working reliably. The `pg_dump` uploads to S3 had been failing silently since a PostgreSQL 9.2/9.6 version mismatch, and the bucket was empty. Azure disk snapshots were enabled for the file servers but not for the database servers. Replication had been broken that night. What actually saved them was an LVM snapshot an engineer had taken by hand six hours earlier. About eighteen hours of downtime, about six hours of data lost.

It would be comfortable to read that as a story about a careless team. It is more useful to read it as a story about a recovery path that had never been executed as a path. Every one of those five mechanisms looked like a line on a diagram. None of them had been asked to produce a usable copy.

This is where the two acronyms earn their keep. A backup age gives you an RPO on paper — how much data you are willing to lose. Only a restore gives you an RTO — how long you are actually unavailable — and only if you have timed it. Until then the number is a hope with a decimal point.

So the drill, then: restore something real, boot it, check it, throw it away, and write down what happened.

## what a restore from the datastore actually reads

The backup server here is Proxmox Backup Server 4.2.15, a container on Debian 13 — the base moved with 4.0 in August 2025 — and the hypervisors run Proxmox VE 9.3.1. PBS started life as a 2018 project, shipped 1.0 in November 2020, and is written in Rust under AGPLv3; I told that story in [the 3-2-1 piece](/posts/backup-strategy-321/), so I will keep the history to one line and spend the space on the part that matters for a restore.

The datastore currently holds 326,746 chunks taking 638 GB on disk, describing 8.62 TB of index data — a deduplication factor of about 13.5x across 51 backup groups. That layout is the reason a restore is not "untarring a file". A container backup is a set of pxar archives plus index files; [the chunk store is content-addressed](https://pbs.proxmox.com/docs/technical-overview.html), and the index is an ordered list of references. Restoring means walking that list and asking the chunk store for each piece by digest, then reassembling the file on the target storage.

Three consequences follow, and all three matter when you are timing a recovery:

- **It is random access, not a stream.** The reads go all over a chunk store shared with fifty other groups, so throughput depends on cache state, chunk locality and the target storage — not just on the size of the archive.
- **Verification and restore are different code paths.** Verify recomputes a digest per chunk and compares it to the chunk's name. It never builds a filesystem, never applies a config, never starts an init. A verified archive is strong evidence, not a recovery.
- **Archive size is not volume size.** Last night's archive is 2.93 GB; the container's root filesystem is 8 GB. The gap is the empty space and the deduplicated, compressible parts.

My numbers, on a restore to local LVM-thin on the other node: the PBS phase moved 2.732 GiB in 32.8 s, an average of 85 MiB/s, and the whole command — volume creation, filesystem creation, data, config merge — took 39 seconds. Starting the result took 4 more.

That 85 MiB/s is a measurement on one guest, on one morning, into one storage. It is worth writing down precisely because it is not a general truth; it is the number I can compare against the next one.

## isolate before you look at it

Here is the configuration the archive carried, with the identifiers masked but the structure intact:

```
net0: name=eth0,bridge=vmbr1,gw=...,hwaddr=BC:24:11:..:..:..,ip=10.1.50.x/24,tag=50,type=veth
```

Restoring to a free VMID copies that line verbatim. The restore I ran did exactly that: same MAC, same IP, same VLAN tag. Had I started the container on `vmbr1`, two guests would have been answering for the same address on the same layer-2 segment — a DNS server fight in which both machines are convinced they are right, and in which the symptom (intermittent resolution, ARP flapping) points at the network rather than at the copy you just made.

The minimal discipline that avoids it:

```console
# pct restore 9001 pbs:backup/ct/553/2026-12-11T01:00:26Z \
    --storage local-lvm --onboot 0
# pct set 9001 --delete net0
# pct start 9001
```

A free VMID, a storage different from the one production uses, `onboot 0` so a node reboot cannot bring the copy back by surprise, and no interface at all before the first boot. No interface means no duplicate address, no DHCP request from a cloned MAC, no accidental service answering on a production VLAN.

There is a shorter route: `pct restore ... --unique 1`. [The manual](https://pve.proxmox.com/pve-docs/pct.1.html) is explicit that it assigns a unique random ethernet address **and** does not adopt the guest uid of the backup. I did not use it, and the difference is instructive.

If the target storage is shared with running guests, the restore also deserves a bandwidth limit — `--bwlimit`, in KiB/s, reads from the archive at that rate — otherwise a recovery competes with production for the same disks at the worst possible moment.

Since Proxmox VE 9.3, every guest carries a *guest identity* in its `meta` property: a random `uid` and a registration time, so that tools can recognize the same logical guest across restores and migrations even when the VMID changes. Restoring to a free VMID adopts the backup's `uid` if no other guest in the cluster holds it. Mine printed:

```
guest identity: backup uid ... is in use by guest 553, keeping uid ...
```

Not an error — the running production container owns that identity, so the copy received a new one. But the line is worth reading, because the same mechanism produces a much better guardrail in the other direction: restoring a backup **over an existing guest** compares the two `uid`s, and refuses the operation when they differ unless you pass `allow-identity-mismatch`. That refusal is precisely the protection against restoring the wrong archive onto the wrong machine — the mistake that a shared VMID makes easy, since backup groups are still named by VMID and an ID reused by a new service piles both services' snapshots into one group.

Two details from that log were worth the drill on their own. The volume is created and formatted before any data arrives, so a failure halfway leaves a real disk with a partial filesystem; and a killed or failed restore can leave a locked placeholder behind, which is cleaned with `pct unlock` then `pct destroy`, checking first with `pvesm list <storage> --vmid <id>` so you do not remove a volume that belongs to something else.

## what I check inside, in what order

A container that starts is not a container that works. The order I used, cheapest first:

**Boot.** `pct start` returned in 4 seconds, `systemctl is-system-running` said `running`, and the service unit was `active` with a fresh `ActiveEnterTimestamp` of 08:04:18 and `NRestarts=0`. The journal showed the daemon reading its config folder and starting clean — no crash loop hiding behind an `active` state.

**Data identity.** This is the check that separates "a container booted" from "the container booted with my data". A SHA-256 of `/etc/dns/dns.config` on the restored copy matched production byte for byte, the zone directory held the same single file, and the modification times matched to the second. A boot check alone would have passed on an empty container with the same image; a checksum does not.

```console
# pct exec 9001 -- systemctl is-active technitium.service
# pct exec 9001 -- sha256sum /etc/dns/dns.config
# sha256sum /etc/dns/dns.config        # same command, production container
```

**Then the honest limits.** I had removed the interface, so nothing proved the service answers queries, nothing proved its clients can find it, nothing proved its TLS material is valid today, and nothing said anything about the other 38 container groups or the 12 VM groups in the datastore. A checksum of a config file is also a weak check for a service whose truth lives in a database — which is exactly why the next drill in the rotation should be the SSO container, where the right check is a query through the application rather than a file hash.

The drill proves one thing well: this archive, on this storage, reconstructs into a system that boots and whose files match the source. Everything else is a separate experiment.

## the restore path has its own failures

A week before this drill, a file-restore task on the same cluster ended like this:

```
Starting download of file: /root.pxar.didx/opt/.../data/stage.json
TASK ERROR: file restore task failed: got timeout
```

One JSON file out of a pxar archive, and the task timed out. Single-file restore is a different mechanism from whole-guest restore — it browses the pxar archive and, for VM images, starts a temporary helper VM to mount them safely — and it has its own timeouts, its own helpers and its own failure modes.

That distinction matters more than it looks. In an incident, the thing you usually want first is not the whole container: it is one database dump, one configuration file, one export. If that is the path you would reach for at 3 a.m., it is the path worth testing at 10 a.m. on a Tuesday. A whole-guest restore that passes tells you nothing about whether the file browser can hand you a 4 GB SQL dump before the session times out.

The other half of the same lesson is about the command itself. During an outage nobody should be reconstructing a `pct restore` line from memory, least of all the part that identifies the archive: `pbs:backup/ct/<id>/<timestamp>`. That timestamp is the entire difference between restoring last night and restoring three weeks ago, and it is one typo away from a different day.

## the record is the deliverable

The drill is worth very little if its result lives in a terminal scrollback. Before anything else, the archive has to be named precisely — the `volid` comes from `pvesm list <storage> --vmid <id>` or the Backups tab of the guest, and it should be copied, not retyped. What I keep, next to the backup policy notes, is a seven-line record:

- when the drill ran, and which guest and archive (`volid` including the full snapshot timestamp);
- target VMID, target storage, and confirmation that the network interface was removed;
- archive size versus restored volume size;
- wall time and the PBS-reported throughput;
- boot result and the service unit's state;
- the exact data check and its expected result — here, a checksum matching production;
- cleanup proof: volume gone, config file gone, no lock, no entry left in any job.

Today's record reads: 2026-12-11 08:02 CET, `ct/553/2026-12-11T01:00:26Z`, target 9001 on local LVM-thin, 2.93 GB archive into 8 GB, 39 s total at 85 MiB/s, boot in 4 s, `technitium.service` active, `dns.config` checksum identical to production, destroyed with the volume and config confirmed gone.

Cadence is a judgement call, and mine is deliberately modest: a drill after any change to the backup jobs or retention policy, after any guest is rebuilt under a reused ID, and otherwise one guest per month, rotating through the five critical ones so each is exercised about once a quarter. The cheapest guest goes first, because the point is to keep the path warm, not to produce an impressive number.

One caution on the cleanup: `pct destroy <id> --purge 1` also removes that ID from backup jobs, replication and HA configuration. On a throwaway ID that is exactly what you want; on anything else it is a silent edit to cluster configuration, so check the ID twice before typing it.

## what the number is worth

A backup job is a statement about the past: something was written. A restore is an experiment about the future: this is what happens when the original is gone. The 39 seconds is not a guarantee, and I would not quote it as one — it is one guest, one storage, one quiet Friday morning, with the nightly backup window closed and nothing else competing for the disk.

The number I actually care about is the one I can reproduce on the day the production container no longer exists. That number only exists if someone has run the command before, booted the copy, checked the data, and written down what surprised them. This morning, what surprised me was not the speed. It was the three lines of configuration that came along for the ride, and the fact that the file-level restore path in the same cluster had already failed once with a timeout.
