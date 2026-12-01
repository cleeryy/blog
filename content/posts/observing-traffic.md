+++
title = "what normal looks like: watching traffic without capturing all of it"
date = "2026-12-01T07:03:07Z"
author = "cleeryy"
authorTwitter = ""
cover = ""
tags = ["homelab", "networking", "monitoring", "observability", "packet-capture", "netflow", "ntopng", "opnsense"]
keywords = ["traffic monitoring homelab", "packet capture cost", "tcpdump dropped by kernel", "snaplen", "netflow history", "ipfix", "sflow sampling rate", "sampling error 1.96/sqrt(n)", "ntopng community edition", "ndpi deep packet inspection", "network baseline", "anomaly detection homelab", "span port vs tap", "opnsense insight", "pf states", "pflog volume", "rfc 5475", "grow offload tcpdump", "retention math pcap"]
description = "Observing traffic is not one act: it is a choice between packets, flows, counters and logs, and each one hides a different dimension. Measured on a lab bench: a full-frame capture wrote 1.9 GB in eleven seconds and dropped 91% of its packets, while a 96-byte snapshot of the same transfer wrote 63 MB and dropped none. Plus the ntop lineage, the sampling arithmetic that decides whether you can see a port scan at all, and the baseline I actually wrote down for my own network."
showFullContent = false
readingTime = true
hideComments = false
+++

*At 07:10 on a Tuesday morning, my firewall was moving 2.9 Mbit/s inbound and 2.7 outbound, in about 449 packets a second, averaging 800 bytes per frame. I know that because I took two counter readings a minute apart and subtracted them. Not because of a graph: the interface graph on the dashboard would have drawn a flat line a few pixels high, which is true and useless at the same time.*

*That gap — between "the line is flat" and "here is what moved, from where, to where, at what resolution" — is the whole subject. And the uncomfortable part is that the second question has no free answer. Every way of watching traffic throws away a dimension, and the choice of which dimension you lose is the actual design decision.*

## every look at traffic is a projection

A packet capture is the most faithful record: full frames, in order, with timestamps. It is also the most expensive, and the expense is paid in bytes, CPU and the silence of what gets dropped.

A flow record is a summary of a conversation: five-tuple, direction, volume, duration, packet count, TCP flags, and whatever else the exporter's template carries. A few dozen bytes where the capture needed megabytes.

A counter is a scalar: bytes in, bytes out, packets in, packets out, errors, drops. Two numbers and a clock is enough to derive a rate, which is why every interface in the world exposes them and why every monitoring system eventually reduces to them.

A log entry is a decision someone already made: this packet matched this rule at this time. It is not traffic observation at all, it is a record of policy, and it is the cheapest thing you have — and often the only thing that survives a long outage.

Four projections of the same wire. They are not competitors, and no single tool gives you all four properly. The rest of this piece is what each one is actually good for, what it costs, and how I decided where to point them at my own network.

## what ntop is, and why its history explains its shape

The tool most people reach for first has a longer history than most homelabs, and the history is the best explanation of its architecture.

The project started in 1998, when Luca Deri — a researcher and network manager at the University of Pisa, back from a stint in Zürich — needed to know what was crossing the university's uplink: gopher, ftp, www. There was no affordable tool designed for that job, so he wrote one: **ntop**, a C program with an embedded web server that captured traffic and presented it in a browser. His own account of it, twenty-five years later, describes a short-term project that turned into a company; the [LISA 2014 paper](https://files.usenix.org/s3fs-public/cdn/lisa14-paper-deri.pdf) is careful to note that the original ntop was, in 1998, the first open-source traffic monitor to embed its own web server.

Fifteen years on, that design had run out of road. The [announcement of the rewrite](https://www.ntop.org/its-time-for-a-completely-new-ntop-say-hello-to-ntopng/), in May 2013, is unusually blunt about why: in 1998 there were few protocols, most of them plain text, few hosts, no phones; by 2013 TCP had become a generic carrier for application protocols, so you needed deep packet inspection to know what you were looking at, and the original code had become, in its author's own summary, spaghetti. **ntopng** — ntop next generation — was the answer, and the 1.0 release landed in 2013.

The rewrite kept the good idea and split the program in three parts that talk over clean interfaces: a monitoring engine in C++ that works on flows, a reporting layer in Lua served by an HTTP server, and a data cache in Redis. Alongside it, ntop built the pieces the engine needed and nobody sold: [**PF_RING**](https://www.ntop.org/products/packet-capture/pf-ring/), a kernel module and user-space library created specifically because capturing a full gigabit on commodity hardware was not possible with the stock path, later extended to zero-copy at 10 Gbit/s; and [**nDPI**](https://www.ntop.org/products/deep-packet-inspection/ndpi/), the library that decides what a flow *is* by looking at its bytes rather than its port. Deri's own retrospective claims DPDK was "inspired" by the PF_RING work — his words, and a claim about influence rather than code, so treat it as reported.

That lineage explains both the strengths and the shape of the thing you install today. The strength is protocol identification: nDPI reads the handshake, so a service on port 8443 is identified as what it speaks, not what its port number suggests, and the classification survives encryption for the protocols whose names appear in the clear. It is also the reason ntopng is hungry: DPI means touching bytes, Redis means a second daemon, and the flow cache means memory proportional to conversations. An independent comparison puts the practical footprint at 300 MB to 1 GB of RAM plus a Redis instance, which is cheap on a server and not free on a small firewall.

The honest ledger, then. **Open and free**: the Community edition is GPLv3, does real-time hosts, flows, DPI, VLAN and country statistics, alerts, and a lightweight on-disk timeseries — genuinely enough to answer "who is using the uplink right now". **Not free, and not obviously signposted**: the community build is described as suitable for small networks, with suggested ceilings of 256 live hosts and 128k live flows; flow history in ClickHouse, per-host history, reports, SNMP and LDAP/OIDC login are Enterprise M and above. There is also a licensing subtlety worth knowing before you build on it: in August 2026 ntop moved a handful of its own dissectors — DNS, QUIC and TLS — to a dual licence, so for-profit users either drop those or buy a commercial licence, while not-for-profit use is unchanged. Nothing a homelab has to worry about, and a decent reminder that the classifier's DNA is a business too.

One last detail that says a lot about the product's honesty: the 2014 design deliberately dropped the built-in NetFlow/sFlow collector that the old ntop carried, because supporting every dialect of the format was a losing game, and routed flows through nProbe instead. Twelve years later the engine does ingest NetFlow, IPFIX and sFlow from exporters directly — but the architecture still answers "what is this traffic" far better than "what happened three weeks ago", and the historical explorer is still a paid edition. Hold that thought, because it is exactly the trade-off this article is about.

## packets: ground truth, priced by the gigabyte

I wanted numbers rather than folklore, so I built the smallest lab that could produce some: two containers on a Docker bridge, `iperf3` between them, and `tcpdump` recording the client's own interface during the transfer. No physical wire, no duplex negotiation, and — this matters — segmentation offload active inside the virtual interface, which is why the capture saw TCP segments of 65,160 bytes, a size no 1,500-byte MTU could ever carry. What follows measures the sink, not the network.

First run: full frames, no rate limit, eight seconds of `iperf3`.

```console
$ iperf3 -c obs-srv -t 8          # 18.5 GB moved, 18.5 Gbit/s
$ ls -l out/full.pcap
-rw-r--r-- 1 root root 1930268653 Dec  1 08:06 /out/full.pcap

$ cat out/full.tcpdump.log
tcpdump: listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
65934 packets captured
750341 packets received by filter
684352 packets dropped by kernel
```

The last three lines deserve a second look before the file size. The capture wrote **1.9 GB in eleven seconds** — about 175 MB/s sustained — and in doing so the kernel dropped **684,352 of the 750,341 packets** the filter handed it. That is 91%, and tcpdump is polite enough to say so in its own summary. Nothing failed; nothing turned red; the file looks perfect. This is the failure mode that matters, because a capture that drops nine tenths of its packets is not a degraded observability tool, it is a sampling tool with an unknown and probably non-uniform sampling policy.

Second run, the same transfer executed again, one flag changed: a 96-byte snapshot, which keeps the headers and throws away the payload.

```console
snapshot length 96 bytes
623297 packets captured
0 packets dropped by kernel
-rw-r--r-- 1 root root 62663984 Dec  1 07:07 /out/narrow.pcap
```

Sixty-three megabytes instead of 1.9 GB — a factor of thirty — and no drops at all. The headers are where the questions live. Who talked to whom, on which port, with which flags, at what size and rate: all of it survives a 96-byte cut. What dies is content: the URL, the certificate subject, the protocol inside the tunnel, the file that was actually transferred.

Third run, to price the useful middle: a rate-limited transfer at 200 Mbit/s, full frames, twenty seconds.

```console
$ ls -l out/cap200.pcap
-rw-r--r-- 1 root root 501508170 Dec  1 07:09 /out/cap200.pcap
17888 packets captured
0 packets dropped by kernel
```

500 MB of payload became a 501.5 MB capture, a ratio of 1.003 — but that ratio is an artefact of the 28 KB aggregated frames this virtual interface produced. On a real 1,500-byte MTU, a 1,460-byte segment becomes a 1,514-byte frame and a 1,530-byte pcap record, so budget **about 5% more than you transferred**: headers, not content, are what accumulates.

Now the arithmetic that decides whether any of this is a homelab plan or a fantasy. At 200 Mbit/s, capture grows at 25 MB/s: **90 GB per hour, 2.2 TB per day**. My measured baseline of 2.9 Mbit/s is 1.3 GB/hour, roughly **31 GB/day** — genuinely affordable for a week of retention on a NAS. Add one 4K stream at 25 Mbit/s and you add 11 GB/hour, 270 GB/day. Run a backup at 100 Mbit/s for two hours and that single window is 90 GB. At a gigabit, 450 GB/hour.

So the budget answer is not "full capture is impossible". It is "full capture is affordable exactly as long as your traffic stays boring" — and the moment you need it is usually the moment it stopped being boring. Which is why the honest design for a homelab is a rolling capture window of minutes to hours with a hard size cap, not a continuous archive.

## flows: a summary that remembers the shape

The alternative to storing packets is storing descriptions of conversations, and that idea is older than most of the internet's current furniture.

Cisco introduced NetFlow on its routers around 1996, in IOS 11.x, as a switching technology before it became an export format; the inventors are credited as Darren Kerr and Barry Bruins, and the US patent is 6,243,667. Version 5 fixed the record layout and became the lingua franca — which is why, thirty years later, "send me NetFlow v5" still works on almost anything. Version 9, published as the *informational* [RFC 3954](https://www.rfc-editor.org/rfc/rfc3954.html), replaced the fixed layout with templates so that a record could carry IPv6, MPLS labels or a BGP next hop; the IETF then took that template design and standardised it as IPFIX, [RFC 7011](https://datatracker.ietf.org/doc/html/rfc7011) — first published in 2008 as RFC 5101, revised as 7011 in 2013, and the version vendors implement today.

sFlow took the opposite bet. [RFC 3176](https://www.rfc-editor.org/rfc/rfc3176.html), published in September 2001 by Peter Phaal, Sonia Panchen and Neil McKee of InMon, describes sampling *packets* — a statistical copy of one in N frames, plus periodic interface counters — rather than maintaining a flow cache. The reason is physical: sampling at 1 in 1,000 can be done in switch silicon, where a per-flow table cannot, and the RFC is explicit that the agent should randomise the skip so that "exactly every Nth packet" is not what gets counted.

That single design choice, the sampling rate, decides what you can see. The standard binomial estimate puts the relative error of a class at 1.96/√c for 95% confidence, where c is the number of samples that landed in it: 25 samples means ±39%, 100 means ±20%, 400 means ±10%. At 1 in 1,000, a port scan of 400 packets yields an *expected* 0.4 samples. Not a weak signal — no signal, with a non-trivial chance of one sample that tells you almost nothing. A single short-lived connection may never be sampled at all.

And sampling is not neutral even when it is dense. [RFC 5475](https://datatracker.ietf.org/doc/rfc5475/) warns that systematic sampling — every k-th packet, or a fixed time slice — biases results whenever the sampling pattern resembles a pattern in the traffic itself. Periodic traffic sampled periodically can be systematically over- or under-counted, and "systematics in the observed process might not be known in advance."

Flows have a second distortion that nobody advertises: a flow does not end when the conversation ends. It ends when the exporter decides — an idle timeout, an active timeout, a TCP FIN — so duration and rate are products of the exporter's configuration as much as of the traffic. Two collectors fed by two vendors' timeouts will disagree about the same conversation, and both will be right by their own definition.

What flows buy for that price is the thing packets cannot give you at scale: the shape of a day. Top talkers by volume, protocol mix over a week, a host that suddenly started talking to an address it never talked to before — all of it in a few megabytes. A hundred thousand flows a day at roughly sixty bytes each is about **6 MB a day**. The same traffic as packets is measured in terabytes. That ratio is the whole argument.

## the firewall already keeps a ledger

Before installing anything, look at what the box in the path already knows. Mine is OPNsense 26.1.11_10, and it holds three records of the same traffic that cost nothing to read.

**Counters.** Every interface reports bytes and packets since boot. Two readings a minute apart give a rate; that is where my 2.9 Mbit/s came from, and it is also where the asymmetry shows up. On the same box, the management VLAN had sent 1.72 GB against 361 MB received, and the production VLAN 47 GB sent against 17.7 GB received — the direction of a homelab is not symmetric, it is dominated by backups leaving and media arriving.

**States.** The pf state table is a live inventory of conversations, with rule labels, ages and byte counters per direction. In the batch I pulled — two hundred rows — 173 were TCP, 26 UDP and one ICMP, across 69 distinct sources and 31 distinct destinations. That distribution is itself a baseline: a home network where one source talks to thirty destinations is a different animal from one where thirty sources talk to one.

**Logs.** With a log rule on a catch-all, the firewall records decisions, and the volume is sobering: the last 400 entries covered **sixteen seconds** — about 25 entries a second, or 2.2 million lines a day. Most of it is DNS and session setup, and the interesting part is the exception rate. In that window, six entries were blocks, all from the CrowdSec rule; the rest were passes. That ratio is the signal — not any individual line.

OPNsense also documents a proper exporter and an on-box analyser under *Reporting → Netflow*, and both were sitting unused in my config: there is no `Netflow` section in the XML at all. That is the cheapest flow pipeline available to me, in software I already run, and I had never switched it on. The plugin route — `os-ntopng`, sniffing interfaces directly or ingesting flows — is the heavier option and buys the thing the built-in analyser does not: application identification by DPI, and per-host behavioural alerts.

## what normal looks like

Here is the part that separates monitoring from observation. A dashboard answers "what is happening now". An anomaly detector answers "what is different from usual". Neither can answer "was this normal?" unless somebody wrote down what normal was, before the thing happened.

Normal is not a number, it is a shape with a period. Traffic has a weekly rhythm — weekday mornings, evening streaming, the 02:00 backup, the 06:00 offsite sync — and any threshold without that period baked in will either fire every night at two or never fire at all.

So the baseline I keep is deliberately boring, four lines per interface, sampled at the same hour:

- **rate in and out**, in Mbit/s, from two counter readings a fixed interval apart
- **packets per second and average frame size** — 449 pps at 800 bytes is a different network from 449 pps at 120 bytes
- **the top five talkers**, by name, not by address, because a list that changes membership is more informative than a list that changes order
- **the count of states and the block/pass ratio** from the firewall log

Four numbers, once a day, is enough to notice that the shape changed. What it does not need is a new tool.

The anomalies worth alerting on are the ones a baseline makes visible and a graph does not:

- a host that appears in the ARP table but not in the DHCP reservations — something joined that you did not name
- outbound bytes far exceeding inbound, from a host that has never served anything
- the same external destination contacted daily at the same hour by a host that should not be scheduling anything
- a DNS burst skewed to NXDOMAIN or TXT, which is what a beacon and a tunnel look like from the resolver's side
- a state count that climbs and does not come back down, which is a leak or a scan in progress

Every one of those is cheap to compute from counters, logs and the state table. None of them requires a single captured packet. That is the argument for building the baseline first: it tells you *when* to spend the expensive observation, instead of capturing everything forever in the hope that the interesting minute is somewhere in the pile.

## where to tap, and what each tap costs

If you do decide to look at packets, the tap point decides almost everything, and each one has a failure mode worth knowing before you build it.

**A mirror port on the switch** (SPAN, or a monitor session) sends copies of frames to one port. It costs no inline risk and needs no extra IP; it also costs ASIC bandwidth, and a busy source port can overflow the mirror destination — silently, in most switches, with no counter that says "I dropped the copy". Rule of thumb from the vendor documentation rather than from my bench: keep the mirrored aggregate well under the destination port's line rate, and remember that a mirror of a full-duplex gigabit link is two gigabits of potential output.

**An inline bridge** — a box with two interfaces, no IP, forwarding everything, capturing as it goes — sees all traffic and can drop or shape it. It is also a single point of failure inserted into your network's only path, and the interesting question is not what happens when the software works but what happens when the bridge host reboots or its disk fills. If you go inline, the box needs a bypass or the network needs a second path, and that is an architecture decision, not a monitoring one.

**The firewall's own exporter** is the cheapest and loses the most: no payload, no per-packet detail, and a sampling policy you did not choose unless you configured it. What it keeps is the thing that matters most of the time — who, when, how much.

**Host-level observation** — `conntrack` on Linux, `sockstat` on FreeBSD, eBPF programs on either — sees one machine's traffic precisely and nothing else. For a container host that is often exactly the right scope: the interesting question is usually "which container did this", and the host can answer it without a tap anywhere.

The rule I ended up with: **tap where the decision is made.** Firewall policy questions belong to the firewall's log; "which service is eating the uplink" belongs to the host's sockets; "what is on the wire" belongs to a mirror, and only for as long as the question lasts. Installing a DPI engine is the right move when the question is "what application", and the wrong move when the question is "how much", because the cheap tools answer "how much" already.

## retention, and the other bill

Two costs get skipped in most write-ups of traffic monitoring, and both are structural.

The first is retention, which I have already priced: 31 GB/day at a quiet baseline, 270 GB/day with a 4K stream, 2.2 TB/day at 200 Mbit/s. The multiplier is not your average, it is your peak, because capture does not politely wait. A rolling window with a hard byte cap — `tcpdump -C` to rotate on size, `-W` to keep a fixed number of files — is the only version of this that survives a busy week unattended.

The second is privacy, which is a strange thing to bring up about your own house and yet is the whole point of DPI: you are classifying the traffic of every device and every person in it. The technical honesty is that encrypted traffic is not opaque to classification — the TLS handshake carries the server name, the QUIC initial carries what it carries, and nDPI fingerprints what it can see. But Encrypted Client Hello removes the server name from that handshake, and a growing share of traffic then becomes "encrypted, probably", classified by behaviour and timing rather than content. An observation stack that assumes it can name every flow will age badly.

There is also a subtler trap in the documentation itself. The vendor's own [licensing matrix](https://www.ntop.org/guides/ntopng/versions_and_licensing.html) marks ClickHouse flow export and the historical flow explorer as unavailable below Enterprise M, and the [flow-dump page](https://www.ntop.org/guides/ntopng/flow_dump/clickhouse/historical_flows.html) says the same in one sentence. A [2026 write-up on homelab traffic analysis](https://asidehouse.com/story/ntopng-watching-where-your-bandwidth-actually-goes/) states that the community edition can export flows to ClickHouse. One of those is wrong, the vendor's matrix is the one that will match your install, and this is why "does the free version do X" deserves a check against the matrix rather than against the third search result. Feature claims drift; licence tables are contractual.

## the ladder

The order I would build this in, if I were starting again, cheapest rung first:

1. **Counters and a clock.** Two readings, fixed interval, written down. This is the baseline, and it costs nothing.
2. **Firewall logs with a category per rule**, so that "blocked" and "passed" are countable and the ratio moves before anything else does.
3. **Flow export to something that keeps a week**, whether that is OPNsense's own analyser, a collector, or ntopng ingesting NetFlow. This is the rung where "what did this host do last Tuesday" becomes a query instead of a guess.
4. **DPI**, when and only when the question is application-level — what is this tunnel, why is this host uploading at three in the morning — and accepting the memory and Redis that come with it.
5. **A rolling packet capture**, capped in size, armed around an incident rather than left running forever.

Each rung answers a question the previous one cannot, and each one is more expensive than the last. Skipping to the bottom of the ladder is how homelabs end up with a Grafana wall nobody reads and a capture directory nobody opens.

## what observation is for

The number I keep coming back to is the 91%. Not because dropped packets are dramatic, but because the failure was invisible: a healthy-looking file, a running process, a green dashboard, and nine tenths of the truth missing. Monitoring tools that fail loudly are a nuisance; the ones that fail quietly are the reason people stop trusting their own telemetry.

Which puts the real deliverable of all this in an odd place. It is not the tool, and it is not the graph. It is a written-down sentence about what your network normally does — 2.9 Mbit/s at seven in the morning, 449 packets a second, six blocks in sixteen seconds — so that when something changes, you notice it before you have to explain it. The observation stack exists to make that sentence checkable, and the best one is the one cheap enough that you actually keep it running.
