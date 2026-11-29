---
title: "Balloons and Bitcoin"
description: "Pico balloons, FLRC, and why expensive low-bandwidth transport fits remote mining."
status: "experimental"
date: 2026-11-28
---

# Balloons and Bitcoin

## What it is

A pico balloon is a small, cheap balloon that can fly at roughly **12 km** and stay up for more than
two years. The hobbyist community flies them with ham radio or LoRa trackers and collects the pings
when they come back. Our variant uses **FLRC** instead of LoRa: similar long-range behaviour, but much
higher throughput.

The goal is not to put a full ISP in the sky. It is to find out whether a balloon can be a useful
**bent pipe** for a small amount of high-value traffic, especially traffic that helps a Bitcoin miner
stay connected where no normal uplink exists.

## What exists today

FLRC has reached **2.6 Mbps on my desk**. I have validated UDP over LR2021 boards, including FIPS
pings and FIPS speed tests. The long-range radio tests are still ahead; the range objective is more
than 100 km, but that is an objective, not a measured result.

The balloon repository contains the ESP32-C3 + RP2040 dual-MCU tracker firmware and ground-station
work, with LR2021 FLRC/LoRa, solar/supercapacitor power and a 3D antenna array. The first custom board
exists. No flight is promised here.

## Why it matters to TollGate and Bitcoin

The value per byte is the key. A miner does not need a Netflix-sized link. It needs the latest block
hash, a way to send nonces, and occasional settlement traffic. Those bytes are extremely valuable
relative to their size.

That creates a possible synergy: a miner with cheap or stranded energy but no affordable Starlink
uplink can pay a balloon operator for a tiny amount of connectivity. The balloon operator gets an
off-taker for an expensive, low-bandwidth transport. Bitcoin gets a more decentralised mining edge.
TollGate is the payment path that lets the two sides settle without accounts.

Whether that is affordable depends on how many balloons a given area needs, and how often. I worked
that out separately: [What does a balloon network cost?](./balloon-cost-model.md).

## Status

**Experimental.** The radio and UDP work is lab-validated. The balloon link is not. A first board exists,
but there is no flight milestone yet and no claim that the link works at distance.

## What is still open

The radio and the metering are tested on the bench. The sky is not:

- a first flight with the tracker and a ground station
- a measured link at range: the 5.7 km walk was continuity, not range
- UDP and FIPS over the balloon rather than over the bench
- the bent-pipe path from one ground station to another

## Get involved

- [`balloon-fresh`](https://github.com/felixfelix-bot/balloon-fresh) — firmware, hardware, BOM and
  the range-test data.
- [`low-layer-tollgate-exploration`](https://github.com/c03rad0r/low-layer-tollgate-exploration) —
  the payment and metering side.
- [`fips`](https://github.com/jmcorgan/fips) — the mesh it rides on.
- If you fly pico balloons, the ground-station and range-test work is where help is most useful.

Issues and questions: open one in the repo, or message the TollGate team on Nostr (`npub1zzt0d0s2f4lsanpd7nkjep5r79p7ljq7aw37eek64hf0ef6v0mxqgwljrv`, also in the [index](./index.md#how-we-work)).

---

[← Back to Thoughts](./index.md) · [Next: What does a balloon network cost? →](./balloon-cost-model.md)
