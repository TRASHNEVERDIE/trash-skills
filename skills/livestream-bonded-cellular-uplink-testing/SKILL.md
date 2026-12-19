---
name: livestream-bonded-cellular-uplink-testing
description: Test bonded cellular uplinks before a mobile livestream so bitrate choices match real coverage.
---

# Livestream Bonded Cellular Uplink Testing

## When to use

Use for outdoor, event, and roaming streams where venue Wi-Fi cannot
be trusted. Bonding multiple SIMs helps only if you measure the
actual route, not the parking lot.

## Workflow

1. Walk the exact route or venue zones at the same time of day as
   the show, running sustained upload tests, not just speed-test
   bursts.
2. Record upload throughput, jitter, and packet loss per carrier;
   bonding works best when carriers fail independently, so prefer
   different networks.
3. Set encoder bitrate to roughly half the worst sustained upload
   you measured, leaving headroom for fades and crowd congestion.
4. Enable adaptive bitrate or SRT-style error correction where
   available and test how the picture degrades when you cover an
   antenna.
5. Carry spare SIMs, charged batteries, and a wired fallback plan;
   know which venue corner had the strongest signal for
   emergencies.
6. Do a private test stream from the worst spot for ten minutes and
   watch the platform's stream-health graph, not just the preview.
7. Brief the host on dead zones so they avoid lingering where the
   signal collapses during key moments.

## Quality checks

- Bitrate is based on worst-spot sustained upload, not peak speed.
- At least two carriers from different networks are bonded.
- A ten-minute private test passed from the worst location.
- Host knows dead zones and the fallback position.

## Pitfalls

- Testing at an empty venue the day before misses event-day
  congestion.
- Speed-test apps measure bursts that live encoders cannot sustain.
- Bonding three SIMs on one carrier fails together in a coverage
  hole.
- Maxing bitrate for quality guarantees buffering when signal dips.
