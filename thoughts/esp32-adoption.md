---
title: "ESP32 TollGate and adoption"
description: "A cheap gate, 11 Mbps in AP+STA mode, and what still stands between the prototype and a user."
status: "prototype"
date: 2026-11-28
---

# ESP32 TollGate and adoption

## What it is

An ESP32 TollGate is the cheapest possible version of the idea: a tiny access point that also connects
to an upstream network, runs a captive portal, and eventually accepts ecash. If it works, a gate no
longer needs a full OpenWrt router. It can be a small board, a solar-powered node, or something a
meetup organiser can hand to a neighbour.

## What exists today

I built an ESP32-S3 captive-portal prototype and ran it as an access point and an upstream station at
the same time. It delivered about **11 Mbps** through the shared radio. The portal was functional; ecash
integration was the next step and is not complete.

The bitaxe ecosystem is adjacent and important. Bitaxe already uses a captive portal for setup, so the
interaction pattern is familiar. A second bitaxe can connect to a first one, receive a block template,
mine against it, and earn vouchers for hash rate. That is not a finished product, but it shows why the
ESP32 form factor matters: the same cheap board can be a gate, a miner controller, or both.

## Why it matters to TollGate and adoption

Price changes who can run a gate. A router is already cheap, but an ESP32 board is cheaper, smaller and
easier to power from solar or a battery. That matters for community networks, remote sites and events
where nobody wants to risk a full router.

The adoption path is also about familiarity. A captive portal on a tiny device is a smaller ask than
asking someone to flash OpenWrt, configure a WAN, and learn a payment wallet. The first version should
be a narrow, reliable gate: connect, pay, get access, recover.

## Status

**Prototype.** The portal and throughput test exist. The ecash integration is not delivered, and the
software is not a supported product. It is a direction that becomes real through maintenance and
hardening, not through another demo.

## What is still open

The portal works and the 11 Mbps number is real. The rest is work:

- ecash on the captive portal, so someone can pay without installing an app first
- a power path that survives a night, not just a bench session
- an enclosure a non-hacker can assemble
- the bitaxe voucher flow, end to end

## Get involved

- [`tollgate-esp32`](https://github.com/felixfelix-bot/tollgate-esp32) — the ESP32 implementation.
- [`tollgate-module-basic-go`](https://github.com/OpenTollGate/tollgate-module-basic-go) — the
  reference implementation the portal talks to.
- [`bitaxe`](https://github.com/skot/bitaxe) — the miner side.
- Open an issue with what you want to try. The repo is small enough to read in an evening.

Issues and questions: open one in the repo, or message the TollGate team on Nostr (`npub1zzt0d0s2f4lsanpd7nkjep5r79p7ljq7aw37eek64hf0ef6v0mxqgwljrv`, also in the [index](./index.md#how-we-work)).

---

[← Back to Thoughts](./index.md) · [Next: Mint on the TollGate →](./mint-on-gate.md)
