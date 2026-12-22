+++
title = "what happens to a photo after the upload"
date = "2026-12-22T07:09:28Z"
author = "cleeryy"
authorTwitter = ""
cover = ""
tags = ["homelab", "immich", "photos", "self-hosted", "backup", "machine-learning", "thumbnails", "storage", "postgres", "vectorchord"]
keywords = ["immich photo pipeline", "self-hosted google photos", "immich backup", "immich database backup restore", "immich thumbnail generation", "immich machine learning clip", "immich facial recognition", "immich storage size", "immich library folder structure", "immich storage template", "immich mobile backup checksum", "immich version 4", "immich history alex tran", "immich futo", "immich agpl license", "vectorchord postgres", "pgvector smart search", "immich trash 30 days", "immich database dump", "immich encoded video transcoding"]
description = "Between a phone's camera roll and 233 GiB of originals, Immich writes a preview, a thumbnail, a search embedding, a face cluster and sometimes a second copy of a video. On one instance: 40,234 assets, 60 GiB of transcoded video, a 411 MiB index with 29,773 embeddings, and fourteen nightly database dumps sitting in the same folder as the photos."
showFullContent = false
readingTime = true
hideComments = false
+++

*The Immich instance in this lab answers for 40,234 assets as of the morning of 22 December: 25,922 photos and 14,312 videos, spanning April 2009 to 20 December. The originals total 254 GB. The filesystem that holds them uses 315 GiB.*

*What lies between the camera roll and that number is a pipeline. One process stores the file, a worker derives thumbnails and previews from it, a Python service turns those previews into embeddings and face clusters, and a nightly job compresses the database into the same folder as the photos. This article follows that chain and measures what each step costs.*

## one upload, a hash, a job queue

The phone runs Immich's official app, a Flutter client whose backup screen lets you pick which local albums to send. Before uploading anything, the app hashes files by content. Immich's [mobile backup documentation](https://docs.immich.app/features/mobile-backup/) describes the purpose plainly: the checksum identifies assets already on the server, "whether uploaded via CLI, web interface, or another device"; matching files are skipped, saving bandwidth. On iOS, photos still living in iCloud have to be pulled into the app's cache before hashing and upload, then the temporary copies are emptied. The same page notes that backup defaults to Wi-Fi only, and that the OS decides when the background task runs — Android features an optional "only while charging" restriction, iOS requires Background App Refresh, and foreground and background upload are two separate mechanisms that do not hand work to each other.

The rest is an HTTP upload to the server's REST API. A new asset is checked against existing checksums, written to its place under the media root, and recorded in Postgres with its checksum, paths and metadata. Then the work becomes asynchronous: the server puts jobs on a queue. The [architecture page](https://docs.immich.app/developer/architecture/) lists what those jobs do — thumbnail generation, metadata extraction, video transcoding, smart search, facial recognition, OCR, storage-template migration, sidecar handling — and notes the ordering rule that matters most here: "Smart Search and Facial Recognition relies on thumbnail generation and automatically run after one is generated."

One property of that first step is worth keeping in mind for the rest of the article. [Immich's FAQ](https://docs.immich.app/FAQ/) answers "Does Immich change the file?" with a flat "No, Immich does not modify the original files." Everything generated during the pipeline is a sibling of the original, not a replacement.

## the project behind the pipeline

Immich is a self-hosted photo and video library: a web app, an Android and an iOS app, and a server that stores your media and indexes it. Its [first release](https://en.wikipedia.org/wiki/Immich) is dated 6 February 2022. The original author is Alex Tran; asked in 2022 what "Immich" means, he replied on a GitHub discussion that it is pronounced like "image" and that in his native Vietnamese it sounds the same ([Wikipedia](https://en.wikipedia.org/wiki/Immich)). The project grew as a private answer to Google Photos, and its [licence changed from MIT to AGPLv3 on 11 February 2024](https://github.com/immich-app/immich/discussions/7023): the announcement argued that AGPL would "keep anyone from using the Immich source code without making their changes public," and added that "Immich will always be free and open-source and will never have any paywalled features." In May 2024 the core team joined FUTO, an organisation funding independent software, to work on the project full time (the announcement was [covered by Linuxiac](https://linuxiac.com/immich-team-goes-full-time-joins-forces-with-futo/) on 3 May 2024).

The pace has not slowed. [Version 2.0.0, released on 1 October 2025](https://immich.app/blog/v2.0.0-release), was the project's first stable release and the start of semantic versioning; [3.0.0 followed on 1 July 2026](https://immich.app/blog/v3.0.0-release) with its first release candidates and a batch of API breaking changes; [4.0.0 arrived on 17 December 2026](https://immich.app/blog/v4.0.0-release) with passkeys, Apprise notifications, HDR previews, a Rust-based directory walker for external libraries (claimed up to 14× faster rescans), and a new default PostgreSQL major version, 19. That last point is real migration work for anyone on the project's Docker images.

Technically, the server is a TypeScript application (NestJS, Express, the Kysely query builder) plus a worker process; the web app is SvelteKit; the mobile apps are Flutter/Dart; all machine learning runs in a separate Python service speaking HTTP, with models in ONNX format and FastAPI in front. Postgres holds metadata and, since the vector-search work, embeddings; Redis via BullMQ carries the job queues. It is a photo library with a phone backup client, not a general file sync tool — the boundary that separates it from Nextcloud or Syncthing.

Two honest weaknesses belong in that portrait. First, major releases move fast and expect migrations: v3 removed endpoints, v4 changes the database default and recommends a cache volume. Second, the cloud backup product bundled with 4.0.0, FUTO Backups, is in [public beta now and will become paid in January 2027](https://immich.app/blog/v4.0.0-release) — the release notes give a $3/month minimum with 500 GB included, then $6.50 per additional TB, with S3 support promised before paid billing starts. Core photo management has stayed free and open source; an easy hosted backup is a different line item.

This instance runs Immich 4.0.0. Its version history lists five versions since 3.1.0 on 14 August 2026, roughly one upgrade a month, the last being the move from 3.4.1 to 4.0.0 at 11:45 on 21 December; by this morning the update check already offered 4.0.1. It is not a Docker Compose stack, though. Immich is installed natively under `/opt/immich` inside the LXC container (ID 276 on pve3, 4 cores, 6 GB of RAM, no GPU): two systemd services, `immich-web` and `immich-ml`, with PostgreSQL 16.16 and Redis listening on loopback. The media root is `/opt/immich/upload`, and the whole container root filesystem is a 512 GiB raw volume hosted on the NAS — a detail that returns in the backup section. The machine-learning model revision is set to v2, and the search model named in the system config is `ViT-B-32__openai`.

## what the disk actually holds

Immich has two storage layouts. With the storage template off — the default for new installs — originals keep an opaque name under an `upload/` folder. With the template on, a job can rename and move them into a readable tree; the [template documentation](https://docs.immich.app/administration/storage-template/) gives the default pattern `Year/Year-Month-Day/Filename.Extension`, with duplicate names getting a sequence number, and notes that a Storage Template Migration job applies a change to what is already stored. Here the template is enabled. The `library/` folder contains two user folders, each with year and day directories and the original filenames intact, down to a path like `…/2023/2023-05-24/20230524_161104_03.jpg`.

What the originals add up to, grouped from the database:

| Type | Assets | Sum of original sizes | Mean |
|---|---:|---:|---:|
| Photos | 25,922 | 43 GB | 1.77 MB |
| Videos | 14,312 | 194 GB | 14.5 MB |
| **Total** | **40,234** | **254.06 GB** | — |

That is the user's data. The storage around it, measured with `du` inside the container:

| Location | Size | What it is |
|---|---:|---|
| `upload/library/` | 233.5 GiB | originals, one folder tree per user |
| `upload/encoded-video/` | 56.3 GiB | 1,761 transcoded MP4 copies of videos |
| `upload/thumbs/` | 6.6 GiB | 29,882 previews and 29,882 thumbnails |
| `upload/backups/` | 2.3 GiB | 14 nightly gzipped database dumps |
| `upload/upload/` | 760 MiB | files still in the non-template upload location |
| `upload/profile/` | 32 KiB | user avatars |
| PostgreSQL database | 411 MiB | metadata, face data, embeddings and indexes |
| rest of the root filesystem | ~15 GiB | by subtraction from `df` (315 GiB used, 504 GiB total); not broken down |

Two honest gaps in that table. `du` reports 233.5 GiB in `library/` where the sum of the database's recorded original sizes is 236.6 GiB — three gigabytes, which I have not chased down. And the 3,967 previews for 14,312 videos are not a typo either; more on that below.

The arithmetic that matters for anyone sizing their own instance: derived media comes to about 63 GiB (mostly encoded video), roughly 27 % of the originals' size. The database costs about 10.5 KiB per asset. And the difference between 254.06 GB (decimal) and 236.6 GiB (binary) is exactly the kind of unit confusion that makes a capacity plan look wrong in both directions.

## the thumbnail is the hinge

Immich's default image settings, from the [system settings docs](https://docs.immich.app/administration/system-settings/), produce a small thumbnail of 250 px in WebP at quality 80, and a large preview of 1440 px in JPEG at quality 80. The same page is explicit about the preview's second job: "Used when viewing a single photo and for machine learning." The [facial recognition docs](https://docs.immich.app/features/facial-recognition/) describe the path: "Face detection sends the generated preview image to the machine learning service for processing," where a detection model finds bounding boxes and a recognition model returns embeddings; the server stores them in Postgres. Smart search similarly turns images into embeddings for CLIP-style vector search, and the [searching page](https://docs.immich.app/features/searching/) confirms Postgres with the VectorChord extension is the index behind it.

The database rows mirror that pipeline almost one for one on this instance:

- 29,882 `thumbnail` file records and 29,882 `preview` file records;
- 25,915 of 25,922 photos have a preview; only 3,967 of 14,312 videos do;
- 29,773 smart-search embeddings, 13,329 face rows, 13,450 OCR rows, 531 people clusters;
- 1,761 encoded-video MP4s.

The count of previews and embeddings stopping near 29,800 while assets sit at 40,234 is a genuine observation, not a rounding artefact. The missing 10,345 are videos. Video thumbnails in Immich are an ffmpeg job, and ffmpeg on phone recordings is a recurring source of issue reports (the project's tracker has several threads about failed video thumbnails); I did not read this instance's job logs to tell whether these are failed, pending, or generated on demand, so I will only state what the file table says. What is certain is that 1,761 videos do have a second, transcoded copy, and those copies are not small.

A single sampled pair gives the shape of the derived cost: one photo's preview is a 368 KB JPEG and its thumbnail a 17 KB WebP, both named after the asset UUID (`…_preview.jpeg`, `…_thumbnail.webp`). Across all 29,882 pairs the measured total is 6.6 GiB, an average of about 117 KiB per generated file. One sampled transcoded video, a `…-MP.mp4`, is 4.4 MB; the measured 56.3 GiB over 1,761 files averages about 33 MiB each, so the hand-picked file was not representative. The machine learning itself is configured with `ViT-B-32__openai`; the project's [own benchmark table](https://docs.immich.app/features/searching/) lists that model at 69.9 % recall, about 1,004 MiB of RAM and 2.26 ms per image (measured on a desktop CPU, not here). It sits at the small, fast end of that table — and the whole thing runs on four CPU cores without a GPU.

One practical consequence comes from the backup docs: if you restore only originals and the database, thumbnails and encoded videos are *derived*, and can be rebuilt by re-running the transcoding and thumbnail generation jobs. It would cost CPU time and a re-run of the machine-learning queue, but it does not require a second copy to exist.

## what a backup has to put back together

[Immich's backup documentation](https://docs.immich.app/administration/backup-and-restore/) starts with the fact that makes this library more than a folder: "Immich stores file paths and user metadata in the database. It does not scan the library folder, so database backups are essential." A restore therefore needs two things in agreement — the asset files and the database that indexes them. The same page gives the ordering rule: stopping the server while copying is cleanest; if that is not possible, back up the database first and the filesystem second, so the worst case is files the database has not heard of yet, not database rows pointing at files that were never copied.

Immich automates half of that. It writes a compressed database dump daily at 02:00 into `UPLOAD_LOCATION/backups`, keeping the last 14 by default, and exposes the dumps in the admin interface. Restore from the web UI (the process changed in v2.5.0) takes a `.sql.gz`, lists the Immich and PostgreSQL version encoded in its filename, and — per the docs — "will wipe the current database and replace it with the backup," creating a restore point first and rolling back if the restore fails. On this instance the folder holds exactly 14 dumps, dated 9 to 22 December, 153 to 168 MB each: the first thirteen carry `v3.4.1-pg16.16`, yesterday's carries `v4.0.0-pg16.16` because it was taken at 02:00 after the 21 December upgrade. Together with the library, that is the whole restore set: the files under `upload/` and one of these dumps.

Which brings up the part of the pipeline that is not software. The Proxmox backup jobs on this cluster exclude container 276 from both nightly vzdump runs, and the lab's notes give the reason: the library is assumed to exist off-site through the phone's cloud backup, so a second copy of 233 GiB was judged redundant. The server itself does not confirm that assumption. The `futo_backups_repositories` table has 0 rows, the rclone job that runs at 06:00 mirrors the Proxmox Backup Server datastore to encrypted Google Drive and does not touch this volume, and the container's root filesystem is an NFS-hosted raw file that Proxmox cannot snapshot. Whatever remains on a phone is whatever was taken on that phone; this library starts with an April 2009 file and includes 14,312 videos, 10,345 of which have no generated preview at all. A phone album and this database are not two copies of the same thing.

And the last item on the restore path has never been exercised: this library has no tested restore of database plus files. The lab's own notes call that "the highest-value hour left on this site." I agree with the note. A dump that has never been fed to a fresh PostgreSQL, with an integrity check against a restored `library/`, is a promise, not a restore — the same distinction as in [a backup is a claim, a restore is a measurement](/posts/untested-backup-is-a-lie/).

## the questions the pipeline asks of you

If you run a self-hosted photo library, most of the work is done for you the moment you upload the first photo. The pipeline makes four decisions on your behalf, and each one is visible in a number:

**Where originals go.** Storage template off means opaque names in `upload/`; on means a human-readable date tree under `library/`, and a migration job if you ever change the pattern. The template changes future paths unless you run that job — worth knowing before you build a backup path around it.

**What is derived.** Thumbnails and previews (about 117 KiB per asset pair here), transcoded videos (56 GiB here, the single largest derived item), embeddings and face clusters in Postgres. Derived data can be regenerated in principle; the price is CPU time and the ML queue, not lost photos. Backing up originals and the database is the minimum; backing up the derived folders saves a rebuild.

**Whether the copy shares a failure domain.** Here the originals and their database dumps sit on the same 512 GiB file system, on the same NFS share, on the same end-of-life NAS. A nightly dump in the folder next to the photos protects against a bad migration or a mistaken delete; it does nothing against the NAS. Under the backup rule I use for every other guest, "same disk as the original" is not a backup tier.

**Whether the restore has been run.** Database dump, originals, correct version, correct PostgreSQL major, and an integrity check — on a throwaway container, not the live one. That test is the only thing that turns the table above into a guarantee.

Nothing in that list is specific to Immich. It is just easier to see with a library whose numbers are this explicit: 40,234 assets, 254 GB of originals, 27 % more for everything derived, a 411 MiB index, and fourteen dumps on the same disk.
