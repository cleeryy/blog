+++
title = "where the bytes live: six storage IDs, one NAS, no SSDs"
date = "2026-12-18T07:02:00Z"
author = "cleeryy"
authorTwitter = ""
cover = ""
tags = ["homelab", "storage", "nas", "nfs", "smb", "zfs", "lvm-thin", "proxmox", "readynas", "datasets", "tiers"]
keywords = ["nas layout homelab", "nfs vs smb", "zfs dataset vs lvm thin volume", "proxmox storage ids", "readynas 2120 v2 end of life", "readynas end of life netgear", "nfsv3 stateless rfc 1813", "nfsv4 single port 2049", "smb3 encryption smb1 disabled samba 4.11", "datasets properties refquota zvol refreservation", "lvm thin discard passdown", "iscsi nfs virtualization ready", "infrant technologies netgear acquisition 2007", "spinning rust vs ssd tier", "failure domain storage tier", "nfs exports everyone sec=sys", "mount nfs 4.2 fallback vers=3", "pve1-storage zfs single vdev"]
description = "Ask where a volume should live and the usual answer starts with media: SSDs for the hot data, spinning disks for the bulk. This cluster has no SSD tier at all — six Proxmox storage IDs, a ZFS pool on one node, two LVM-thin pools on the other, and one four-bay ReadyNAS that speaks NFSv3 and SMB. What a dataset really adds over a thin volume, what the two doors of a NAS demand of their clients, and what the tier table is actually protecting."
showFullContent = false
readingTime = true
hideComments = false
+++

*Ask where a volume should live and the answer usually starts with media: SSDs for the hot data, spinning disks for the bulk. In this cluster that first cut does not exist. Every disk the two hypervisors present reports itself as rotational, and the bulk sits on a four-bay NAS from a product line its manufacturer has declared end-of-life.*

*The layout still has tiers — it just has six storage IDs, two nodes, one network appliance, and no SSD in the picture. Measured on the morning of 18 December: what each tier is made of, how the same guest disk becomes a dataset on one node and a thin volume on the other, and why a NAS answers two protocols with two entirely different sets of rules.*

## what decides where a volume goes

In Proxmox, storage begins as a vocabulary. `/etc/pve/storage.cfg` is a single file shared by the cluster — every node reads the same version — and each entry in it is a storage ID. That ID is what a guest's configuration mentions when it says where its disk is, what the backup job targets, what the ISO browser opens. A pool that is not in that file does not exist as far as the hypervisor is concerned, whatever `lsblk` says about it.

Here is the file's content as of this morning, row by row, with what `pvesm status` reports from the node that owns each one:

| Storage ID | What it is | Where | Size | Used |
|---|---|---|---|---|
| `local` | directory (`/var/lib/vz`) | pve1, pve3 | 78 GiB / 94 GiB | 16.7 % / 15.9 % |
| `local-lvm` | LVM-thin `pve` on `/dev/sda3` | pve3 | 2.57 TiB | 51.65 % |
| `local-lvm` | LVM-thin `pve` on `/dev/sda3` | pve1 | 171 GiB | 56.42 % |
| `local-lvm-vd1` | LVM-thin `vd1` on `/dev/sdb` | pve3 | 2.45 TiB | 39.14 % |
| `pve1-storage` | ZFS pool | pve1 | 1.09 TiB | 14.71 % |
| `nas` | NFS, `192.168.1.16:/data/pve` | pve1, pve3 | 2.00 TiB | 70.46 % |
| `pbs` | Proxmox Backup Server datastore | pve1, pve3 | 1.44 TiB | 46.95 % |

Six IDs, seven rows, because one of them is a different pool on each node. `local-lvm` is the same name on pve1 and pve3 and two unrelated volume groups: 2.57 TiB on the big node, 171 GiB on the small one. That is worth fixing in memory before reading any `rootfs:` line, because an ID is an address, not a disk. And two of the IDs exist on one node only: `local-lvm-vd1` belongs to pve3, `pve1-storage` to pve1 — from the other node, `pvesm status` simply lists them as disabled, which is not a fault but a scope.

A guest then names its own corner of this table directly. The backup server, for instance, declares `rootfs: local-lvm-vd1:vm-578-disk-0,size=1500G`. Read that left to right and you have the whole storage decision: the ID, the volume, the size. The question "where should this VM live" is answered by that first token, and nowhere else.

## everything the cluster writes to is rotational

What is behind those IDs on the two nodes, as `lsblk` sees it:

```
# pve3
NAME   MODEL            ROTA  SIZE   TRAN
sda    PERC H730P Mini    1    2.7T
sdb    PERC H730P Mini    1    2.5T
sdc    IDSDM              1   29.8G  usb

# pve1
NAME   MODEL            ROTA  SIZE   TRAN
sda    MR SAS 6G 1GB      1  278.9G
sdb    MR SAS 6G 1GB      1    1.1T
```

Both nodes hide their disks behind hardware RAID controllers, so Linux sees two virtual drives each and the real members never show up in the block table. The controller is still happy to report them for what they are: `ROTA` 1, and the same value in `/sys/block/sda/queue/rotational`. On pve3, `sda` is a RAID5 over six 600 GB SAS disks (2.72 TiB usable), `sdb` a RAID5 over four 900 GB SAS disks (2.45 TiB); on pve1, `sda` is a RAID1 of two 300 GB drives and `sdb` a RAID5 of five, which holds the ZFS pool.

So the honest description of this cluster's media strategy is that it does not have one. Every pool in the table sits on a rotational device, and I have not benchmarked IOPS or latency on either one, so I will not tell you what an SSD tier would gain here in numbers. What I can tell you is one property that does change with the controller: discards. On both nodes, every block device reports `discard_max_bytes = 0`, and both thin pools have `discards = passdown`. A `pct fstrim` run reaches the controller and stops there; freed blocks inside a guest stay allocated until the volume is gone.

There is one data point that looks like a contradiction. On 26 October, before the November rebuild, a trim pass on pve3 returned roughly 330 GB to the thin pool. That pool then spanned five physical members — the 2.7 TiB controller disk plus four 838 GiB disks that had been passed straight to a test VM. Whether the reclaimed space came from those direct-attached disks is a reasonable guess and an unverified one; the pool has since been rebuilt onto a single controller drive, and with `discard_max_bytes` at 0 there is nothing for a trim to reclaim.

The only NVMe drives in the inventory are in a desktop workstation, which is a client. That sentence matters more than it looks: "tier 1 on NVMe" is not a thing you can find here, and the layout below still works. Whatever a tier is protecting, it is not mostly protecting IOPS.

## a dataset is a file system with a property sheet

ZFS is the one place in this cluster where a storage object carries its own identity. The filesystem was [designed at Sun Microsystems](https://en.wikipedia.org/wiki/ZFS) — development started in 2001, the announcement came in September 2004, the source was released with OpenSolaris in 2005 — and after Oracle acquired Sun in 2010 and closed the code, development continued under illumos and, from 2013, the coordinating OpenZFS project, whose codebase merged with ZFS on Linux as OpenZFS 2.0 in 2020. It has outlived the operating system it was written for, which is roughly the pitch for giving your guests object-level properties.

A ZFS pool is a pile of space; [datasets are how it is carved up](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Datasets/Datasets%20and%20Properties.html). A dataset is a file system, a block device (`zvol`), a read-only snapshot, or a bookmark, and each one carries a property sheet: where it mounts, how it compresses, how big a record it writes, whether it is read-only, how much space it may occupy. Properties are inherited down the name hierarchy, which is why the documentation advises naming deliberately. Creating one is cheap and preallocates nothing, so the usual practice is many small datasets instead of one big file system with directories.

On pve1 that is exactly the shape of `pve1-storage`: one pool, 1.09 TiB, sitting on a single partition of the MegaRAID RAID5 virtual disk (`ashift 12`, `recordsize 128K`, compression on, `atime` on, `autotrim` off). Inside, eleven datasets:

- nine container root filesystems, named `subvol-<id>-disk-0`, each with its own `refquota` — from 2 GiB up to 128 GiB — and its own compression ratio, which ranges from 1.85× on one container to 8.46× on another;
- one zvol for a VM disk, `vm-105-disk-0`: 128 GiB logical, 16 KiB blocks, `refreservation 130G`, referenced 31.8 GiB, compression 1.30×;
- one snapshot, `subvol-2590-disk-0@pre-artex-20261208`, 2.43 GiB.

The pool reports a 1.81× compressratio overall, and the last scrub, on 13 December, says `repaired 0B ... with 0 errors` after 14 minutes. That scrub can detect a bad block, because ZFS checksums every block against its own address; it cannot repair one, because this pool has a single vdev on a controller virtual disk and no parity of its own. Redundancy here belongs to the RAID5 below. The property sheet belongs to ZFS.

One accounting detail from that same morning is the best illustration I know of what "dataset" buys. `zpool list` says the pool is using 60.2 GiB, 5 % of its 1.09 TiB. `zfs list` says the root dataset is using 159 GiB and has 919 GiB available. Both are right. The zvol reserves its full logical size (`refreservation 130G`) and that reservation is charged against the dataset's `used`, while only about 32 GiB is referenced and less still allocated after compression. Physical space and charged space are two different questions, and a dataset is the object that can answer both.

## the same guest disk on the other node is a different thing

pve3 has no ZFS. It runs the two LVM-thin pools from the table, `pve` (30 logical volumes) and `vd1` (three: the thin pool itself, a 200 GiB disk at 44.94 %, and the backup server's 1.46 TiB root filesystem at 59.52 %). There, a guest disk is a logical volume in one shared pool: `vm-125-disk-0`, `vm-129-disk-0`, and so on — containers and VMs alike are named this way. A snapshot is a volume too, which is how you end up with `snap_vm-129-disk-0_pre-indexer-heap2g-20261125` sitting in the same table, charged to the same budget.

The difference from a dataset is not disk space, it is the unit of accounting. An LVM-thin volume has a size and a pool percentage; it does not have a compression ratio, a record size, a quota hierarchy or a mount point of its own. The `pve` thin pool has 3.08 % metadata in use and shares one 2.57 TiB budget across all thirty volumes. Delete data inside a guest and the thin pool only learns about it if a discard arrives — and on this hardware none does. The pool stays at 51.65 % until a volume is destroyed.

Then there are the guest root filesystems that are neither: fourteen containers keep theirs on the NAS, in a directory inside an NFS export. Proxmox stores them as plain files under the export; there is no dataset, no volume, no per-guest quota in the hypervisor's sense, just a path on a remote appliance with its own permission model.

Three kinds of object, three storage models: a dataset with a property sheet, a slice of a shared pool, a directory on a network share. In the Proxmox UI they can look like the same row in a table.

## the NAS has two doors

The external appliance is a Netgear ReadyNAS 2120 v2, a four-bay rackmount chassis with a Marvell Armada XP dual-core at 1.6 GHz, 2 GB of RAM and two gigabit ports. Its line has a longer story than most home gear. Infrant Technologies, founded in March 2001 in Fremont, built the ReadyNAS family around its RAIDiator software and a proprietary expandable RAID; Netgear [bought Infrant in May 2007 for $60 million in cash](https://www.sec.gov/Archives/edgar/data/1122904/000089161807000283/f29925exv99w1.htm), and the line continued through a software rewrite to ReadyNAS OS 6, which split it from the older RAIDiator devices. The [data sheet](https://www.downloads.netgear.com/files/GDC/datasheet/en/RN2120v2.pdf) of this very model calls it "virtualization-ready with iSCSI and NFS support" — it was sold to do, a decade ago, what it does now for this cluster.

The end of that story is a knowledge-base page. Netgear's [ReadyNAS downloads page](https://kb.netgear.com/20684) opens with "ReadyNAS storage systems and ReadyNAS software are end-of-life", and the downloads are frozen; ReadyCLOUD is discontinued. The appliance runs 6.10.10 and will keep running it, with no expectation of a security patch. That is the context for everything below: a competent 2014-era file server that happens to be the cluster's biggest single point of failure.

What it exports, from `showmount -e`:

```
Export list for 192.168.1.16:
/home        *
/data/pve    (everyone)
/data/medias (everyone)
```

All three exports are visible to anybody. Access control on NFS is therefore the network and the appliance's own settings, not the client's identity — worth knowing before writing firewall rules around it. The mount the hypervisors get is NFSv3, and the kernel's option line records exactly what that means:

```
192.168.1.16:/data/pve on /mnt/pve/nas type nfs
 (rw,relatime,vers=3,rsize=131072,wsize=131072,namlen=255,
  hard,proto=tcp,timeo=600,retrans=2,sec=sys)
```

A quick look at the server's RPC registry says why. `rpcinfo -p` lists program 100003 (NFS) with versions 2 and 3 only, on port 2049; `nfs_acl` 2 and 3; and then the NFSv3 sidecars, each behind a port the server chose: when I queried, `nlockmgr` answered on 56101/udp and 41045/tcp, `status` on 39658/udp and 39617/tcp, `portmapper` on 111, and the kernel's own verbose mount log showed it reaching `mountd` on 60673/udp. No version 4 exists. Ask the kernel for NFSv4 explicitly and it says so:

```
# mount -t nfs4 192.168.1.16:/data/pve /tmp/nfs4probe
mount.nfs4: Protocol not supported
```

What makes this work anyway is that `mount -t nfs` — the form Proxmox uses, with no version option because `storage.cfg` sets none — falls back on its own. Verbose output shows the try, try, try, then the surrender:

```
mount.nfs: mount(2): Protocol not supported      (vers=4.2)
mount.nfs: mount(2): Protocol not supported      (vers=4.1)
mount.nfs: mount(2): Protocol not supported      (vers=4)
mount.nfs: trying 192.168.1.16 prog 100003 vers 3 prot TCP port 2049
```

NFSv3 is the 1995 revision ([RFC 1813](https://www.rfc-editor.org/rfc/rfc1813.html)), and its defining property is in the first paragraph: "the NFS version 3 protocol assumes a stateless server implementation". The server keeps no state about clients; locking is delegated to a separate Network Lock Manager program; mounting is a separate protocol as well. That is why there are several RPC services to reach, on ephemeral ports, and why a firewall in front of an NFSv3 server needs to allow port 111 and the mount and lock daemons, or pin them to fixed ports. The 2000 NFSv4 revision ([RFC 8881](https://www.rfc-editor.org/rfc/rfc8881.html) for 4.1) fixed that by consolidating everything on TCP 2049 and making the protocol stateful with leases and built-in locking — and added optional Kerberos via RPCSEC_GSS, which is also not in play here: this mount authenticates with `sec=sys`, numeric UID and GID as the client reports them.

On the other door, SMB. `smbclient -L` on the same address, anonymous:

```
        Sharename       Type      Comment
        ---------       ----      -------
        disque-dur      Disk
        IPC$            IPC       IPC Service ("storage")
SMB1 disabled -- no workgroup available
```

One share plus the administrative IPC$, announced under the factory hostname `storage`, and a notice that the client's SMB1 support is switched off — Samba 4.22 on Debian 13 no longer offers it by default, and has not since [4.11 in September 2019](https://www.samba.org/samba/history/samba-4.11.0.html). Trying to connect to the share anonymously gets `NT_STATUS_ACCESS_DENIED`, which is what a share without guest access should say.

The two protocols share a birthday decade and nothing else. SMB was designed at IBM by Barry Feigenbaum in 1983 to turn DOS local file access into a network file system; Microsoft carried it through LAN Manager and Windows, introducing SMB2 with Windows Vista in 2006 and SMB3 with Windows 8 and Server 2012 in 2012, adding encryption, multichannel and RDMA transport to the [feature set](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-feature-descriptions). On the Unix side, Andrew Tridgell wrote the first Samba in 1991–92 by reverse-engineering a DEC server's protocol; today Samba is the reference free implementation and SMB is still the native sharing protocol of macOS and Windows. [NFS](https://en.wikipedia.org/wiki/Network_File_System) came out of Sun Microsystems in 1984 and grew up inside the Unix world, as a kernel-level file system with RPC on the wire.

The practical split follows from that history. NFS asks the client to be a trusted kernel speaking UID numbers; it suits servers that already share a numeric identity space, which the two hypervisors do — and that same trust is why "everyone" in an exports list is a bigger statement than it sounds. SMB asks the client to log in, with a username, a password, and per-share permissions; it suits laptops, desktops and phones, where the user is a person with an account. Neither protocol is better in the abstract; they have different notions of who the user is, and the NAS will speak whichever one the client came in with.

This is also where I have a documented lesson rather than a preference. During last month's recovery work on the other ReadyNAS, the same credentials were rejected over SMB with `STATUS_LOGON_FAILURE` while the rsync path into a share worked; and a share configured read-only for rsync let the login succeed only to reset the connection the moment rsync began writing. Both are recorded in my backup notes as one line: for that appliance, an SMB mount is not a fallback. If the recovery path is supposed to work, it has to be tested over the protocol you will actually use.

## a tier is a failure domain, not a speed class

Re-read the table from the top with a different column in mind: not how fast, but what fails together.

`local-lvm` on pve3 is one 2.57 TiB thin pool shared by every guest that does not live on the NAS. If it is lost, they are all lost together — and on 22 November it was. One disk in a five-member pool started dropping, I/O errors surfaced inside guests, and in the end the pool was deleted and rebuilt from scratch on a single controller disk. Everything on it went, including the backup server, which at that point lived on the very pool it was protecting. The recovery came from a cold mirror on the other ReadyNAS, with the encrypted Google Drive copy as a fallback.

That is the origin of `local-lvm-vd1`. It is a separate thin pool on a separate array, and it holds three volumes, two of which matter: the backup server's 1.5 TB root filesystem and its datastore. The point is not that the backup server is safe — it shares the chassis, the power supply and the room with everything it protects. The point is that a failure of the production array no longer takes the recovery copy with it in the same second. "A backup server hosted on the pool it protects is not a backup" is the sentence I had to learn in November; this is what implementing it looks like in LVM.

`pve1-storage` is the other independent thing: one node, its own controller, its own RAID5, its own ZFS pool, ten workloads whose root disks have individual properties. It fails with pve1 and with nobody else. The `nas` is the loudest single point in the cluster: one four-bay appliance, past its support life, carrying 14 container root filesystems plus 1.3 TiB of disk images, 87 GiB of old `dump` archives, 91 GiB of a recovery copy from November and 2.1 GiB of templates. Those 14 containers include both Cloudflare tunnels and the monitoring stack. If the NAS halts, the hypervisors stay up and some of the lab's most visible services stop answering.

Two habits follow from that. First: the bastion was moved off NFS on 2 December, after an I/O stall on pve1 kept it from booting for two hours — a SSH entry point whose root filesystem lives on a network export has no way back in when the network is the problem. Fourteen other containers still live on the export; that is a deliberate trade of resilience for cheap mobility, and it should not be forgotten. Second: the two numbers "2 TB" and "5.44 TB" both describe the NAS and neither is a typo. The 2.00 TiB figure is the `/data/pve` export, currently 70.46 % used. The whole appliance's volume was 5.44 TB with 1.79 TB free at its last audit; and the `/data/medias` export — a third door, consumed by the media stack through a firewall alias — stood at 3.0 TB with 320 GB free on 24 November. Plan capacity against the appliance, not against one export.

Outside the cluster there are two more copies, with different jobs. The Proxmox Backup Server datastore sits on `vd1` at 693 GiB of 1.44 TiB (46.95 %) and is mirrored at 06:00 by `rclone` to an encrypted Google Drive folder; and the other ReadyNAS, 3.63 TB in RAID 0, holds a cold mirror of that datastore. RAID 0 means a single disk failure loses the whole 3.63 TB, which is why it is a destination and never a source of truth, and why it is not registered as a Proxmox storage at all: an export crossing the two sites would make the cluster depend on the link that connects the two buildings. A copy that cannot survive a failure is still useful as a copy, as long as you never mistake it for the original.

## the checklist before drawing your own table

None of this is a recipe. It is four measurements that turned out to decide more than the media spec sheet, each with the command that produced it here.

**Which object is behind the name.** `pvesm status` on each node, not one — an ID can mean different pools on different nodes, and can be scoped to a single node. Then read one guest config line (`pct config <id>` or `qm config <id>`) and find the storage after the colon. That token is the whole answer.

**What the device actually is, and whether it gives space back.** `lsblk -d -o NAME,MODEL,ROTA,SIZE,TRAN` for the media and the controller in front of it, `/sys/block/<dev>/queue/discard_max_bytes` for trim. Both of mine read 0; the thin pool was set to pass discards anyway. If you plan to delete big things, this line decides whether the pool ever notices.

**What the server genuinely speaks.** Run the probes instead of reading the data sheet: `rpcinfo -p`, `showmount -e`, `smbclient -L //<host> -N`, and a verbose `mount -t nfs` into a scratch directory. One of them found that the NFSv4 the client tries first does not exist on this appliance, and that the mount succeeds only because the kernel falls back to v3. In the other direction, `smbclient` reported the SMB1 removal and refused the anonymous login — three lines that say more about the permission model than the product page.

**What breaks with what.** Draw the rows by shared failure, not by speed. The thin pool, the controller array, the NAS chassis, the backup array, the other site: each group is one row, and a workload belongs to the group that takes it down. The 22 November incident is what this check looks like when you skip it until it is enforced: production disks and the backup server shared a thin pool, one failing disk took both, and the only copies left were the ones that did not share the failure.

## what the layout says

If an SSD arrived tomorrow and replaced `local-lvm`, almost no sentence above would change. The datasets would still be the only objects with a property sheet; the folders on the NAS would still be folders; the exports would still say "everyone"; the backup server would still need its own failure domain; and the 14 containers on the NAS would still go dark when a 2014 appliance in end-of-life status stops answering. Media speed would improve one column that this article never filled in.

That is the test of whether a storage table is really a design. What it has to name is not the disk type — it is which copy survives which failure, who owns the object's properties, and which client speaks which protocol. The rest is capacity planning, and that is the easy part.
