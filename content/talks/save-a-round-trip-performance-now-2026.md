---
date: 2026-11-20
title: 'Talk "Save a round trip: optimizing for IETF''s Happy Eyeballs v3" @performance.now()'
tags: [tech, talk, firefox, networking, happy-eyeballs, http3, quic]
---

I gave a talk at [performance.now() 2026](https://perfnow.nl/) in Amsterdam.

Newer web protocols save round trips. TLS 1.3 cut one from the handshake, QUIC folds the transport and TLS handshakes into a single one, and QUIC 0-RTT sends the request in the very first packet. Yet rolling out a new protocol is hard: antivirus software, VPNs and the odd UDP-blocking network break HTTP/3.

Happy Eyeballs v3, which the IETF is standardizing, makes the rollout safe. The browser races its options (IPv4 or IPv6, QUIC or TCP) and keeps whichever connects first. In a Firefox Release experiment it raised the share of page loads over HTTP/3 from 20.1% to 25.6% and made first contentful paint faster at every percentile.

But clients can only race what servers offer. Serve HTTP/3, advertise it with an Alt-Svc header and an HTTPS DNS record (so even the first connection uses it), enable 0-RTT, and check your site on [savearoundtrip.com](https://savearoundtrip.com). Servers advertise, clients race.

- **Slides: [mxinden-bot.github.io/slides/15-perfnow](https://mxinden-bot.github.io/slides/15-perfnow/)**
- **Recording: [conffab.com](https://conffab.com/presentation/save-a-round-trip-optimizing-for-ietfs-happy-eyeballs-v3/)**
