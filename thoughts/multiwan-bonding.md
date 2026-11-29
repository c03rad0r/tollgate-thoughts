---
title: "Multi-WAN bonding"
description: "MPTCP bonding in daily use; the missing pieces are the UI and a bonding server that accepts ecash."
status: "in use / partial integration"
date: 2026-11-28
---

# Multi-WAN bonding

## What it is

Multi-WAN bonding uses Multipath TCP to split traffic across several uplinks and recombine it at a
bonding server. If a router has three one-megabit connections, it can behave like a three-megabit
connection, provided the far side has enough capacity to reassemble the paths.

That is useful for a TollGate operator. Instead of buying one expensive uplink, they can combine
several cheap or intermittent ones and sell the aggregate. A marina, a campground, a workshop or a
temporary event can offer a better connection than any single line would allow.

## What exists today

The MPTCP work is not theoretical. I use multi-WAN bonding as my daily driver in production. The
router-side work has been merged into the TollGate module at the tip of main; the remaining work is
surfacing it in the UI and making the bonding server speak the TollGate protocol.

Today the bonding server still carries the usual account and identity baggage: a user name, a
subscription, or a server you control. The goal is to turn it into a TollGate so that any bonding
server can accept ecash and serve any payer. That removes the account layer and makes the operator
portable.

The same server can also be a FIPS exit node, which is useful for mobile gateways and for enforcing
per-user access when the device doing the selling cannot run firewall rules.

## Why it matters to TollGate and adoption

Bonding turns connectivity into something an operator can improve incrementally. They do not need a
fibre build; they can add uplinks as demand grows. That is a realistic business case for a small
operator: buy capacity in small pieces, combine it, sell access without accounts, and let the protocol
settle the difference.

It also makes the network resilient. If one uplink disappears, the bond can continue on the others
rather than dropping the whole gate.

## Status

**In use / partial integration.** The MPTCP plumbing is in daily use and partly merged. The UI and the
TollGate-speaking bonding server are still open work. This is a near-term commitment in the
application, not a claim that the full product is finished.

## What is still open

Bonding already runs in production here. What is missing is the product:

- an interface, so bonding is a toggle rather than a config file
- a bonding server that accepts ecash and serves any payer
- FIPS exit behaviour on the same box
- policy for what happens when one path degrades

## Get involved

- [Ritik's](https://github.com/Rits1272) [`tg-mptcp-server`](https://github.com/Rits1272/tg-mptcp-server) — the server deployment.
- [`tollgate-module-basic-go`](https://github.com/OpenTollGate/tollgate-module-basic-go) — the
  router side; bonding is at the tip of main.
- [`fips`](https://github.com/jmcorgan/fips) — the exit-node integration.
- If you run MPTCP in production, your failure stories are welcome.

Issues and questions: open one in the repo, or message the TollGate team on Nostr (`npub1zzt0d0s2f4lsanpd7nkjep5r79p7ljq7aw37eek64hf0ef6v0mxqgwljrv`, also in the [index](./index.md#how-we-work)).

---

[← Back to Thoughts](./index.md) · [Next: FLRC, UDP, custom boards and bent-pipe radios →](./flrc-udp-custom-boards-bent-pipe.md)
