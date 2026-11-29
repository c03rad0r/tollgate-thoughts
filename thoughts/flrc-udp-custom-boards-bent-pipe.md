---
title: "FLRC, UDP, custom boards and bent-pipe radios"
description: "FLRC at 2.6 Mbps on the desk, UDP over LR2021, custom boards, and the balloon as a paid bent pipe under FIPS."
status: "lab-validated / experimental"
date: 2026-11-28
---

# FLRC, UDP, custom boards and bent-pipe radios

## What it is

This is the transport research under the balloon work. FLRC is a radio mode with LoRa-like range and
much higher throughput. On the desk it has reached **2.6 Mbps**. The question is whether that survives
distance well enough to carry UDP and FIPS traffic, rather than only tiny telemetry packets.

The balloon is not a FIPS node in this design. It is a **bent pipe**: the base stations on either side
are FIPS nodes, and the balloon relays their traffic. That means the balloon can charge for transport
without pretending to terminate the mesh.

## What exists today

UDP over LR2021 boards is validated. I have run FIPS pings and FIPS speed tests over the radios. The
custom board work exists, including the ESP32-C3 + RP2040 dual-MCU tracker and the LR2021 radio path.
The long-distance radio test is still ahead; the 100 km objective is not a measured result.

This is the same pattern as the other workstreams: the prototype exists, the landing and maintenance do
not. Vibe-coding a transport demo is fun; making it survive weather, power, timing and firmware churn
is the work.

## Why it matters to TollGate and Bitcoin

A bent-pipe radio can extend a FIPS mesh across a distance no single community network can bridge. If
the balloon can charge for the bytes it carries, the transport has a business model instead of
depending on donations. That is the low-layer TollGate idea applied to a radio link.

For Bitcoin, the same link can carry the latest block hash to a remote miner and carry nonces back.
The value per byte is high, so an expensive link can still be rational for that traffic. The balloon
does not need to carry video; it needs to carry the small pieces that make mining and mesh
participation possible.

## Status

**Lab-validated / experimental.** UDP and FIPS behaviour have been tested on the bench. The
long-distance link, flight hardware and production integration are not done. This is not a flight
commitment.

## What is still open

UDP and FIPS work on the bench. Range does not:

- a long-distance measurement
- flight hardware that survives power cycling and weather
- production integration of the radio path
- the boundary of what a paid transport can honestly promise

## Get involved

- [`balloon-fresh`](https://github.com/felixfelix-bot/balloon-fresh) — radios, boards, measurements.
- [`low-layer-tollgate-exploration`](https://github.com/c03rad0r/low-layer-tollgate-exploration) —
  the metering side.
- [`fips`](https://github.com/jmcorgan/fips) — the mesh.
- [`tollgate-esp32`](https://github.com/felixfelix-bot/tollgate-esp32) — the cheapest radio node.
- If you do RF, the range campaign is the open invitation.

Issues and questions: open one in the repo, or message the TollGate team on Nostr (`npub1zzt0d0s2f4lsanpd7nkjep5r79p7ljq7aw37eek64hf0ef6v0mxqgwljrv`, also in the [index](./index.md#how-we-work)).

---

[← Back to Thoughts](./index.md) · [Next: Landing the OpenWrt feed →](./openwrt-feed.md)
