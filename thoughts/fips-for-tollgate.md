---
title: "How FIPS is useful to TollGate"
description: "Self-generated identity, no public-IP authority, chained TollGates, and FIPS exit nodes for mobile gateways."
status: "prototype / integration"
date: 2026-11-28
---

# How FIPS is useful to TollGate

## What it is

FIPS is a mesh networking stack where identity is a public key, not an address assigned by an ISP.
That changes what a TollGate network can become.

With ordinary IP, a TollGate chain runs into NAT and private address ranges. If my gate connects to
yours, your DHCP server gives me a private address. If the network grows, someone still needs a public
IP address, and public addresses are allocated down a tree that starts at IANA. TollGate can move the
cost of connectivity to users, but it cannot make the underlying address system self-sovereign.

![Two panels. Top: IANA allocates blocks to regional registries, then ISPs, then a subscriber with
one public address and a NAT box beneath. Bottom: six FIPS nodes, including three TollGates,
connected as a mesh, each address derived from its own key.](assets/address-tree-vs-mesh.png)

*Above: addresses are allocated downward, and everything behind NAT is unreachable. Below: every
TollGate is a FIPS node, so there is no public/private split, no NAT, and no parent to pay.*

FIPS replaces that with a public key mapped to an IPv6 address. You generate the identity yourself.
There is no private/public split that requires an authority to allocate space, and no central map that
has to be current for routing to work.

## What exists today

TollGate can use FIPS as the transport instead of relying only on captive portals. The low-layer
repository has a live three-node FIPS-local UDP service, exercised in the lab. FIPS exit nodes are
also being developed: a node with a normal internet uplink can enforce per-user access for traffic
that reaches it through FIPS.

A phone cannot run the firewall rules a captive portal uses to open and close a session. A FIPS exit
node enforces that policy outside the phone, which makes a phone-based gateway conceivable.

## Why it matters to TollGate and Bitcoin

FIPS turns independent TollGates into a mesh that can bridge distance. People who do not know each
other can each build a piece, and the pieces interoperate without a central ISP or address authority.
TollGate is the payment path between them.

For Bitcoin, that means connectivity infrastructure can be built and paid for by its users, including
in places where no ISP will build. It also means a miner or node can be reachable without asking an
authority for an address.

Because every gate has its own identity, payment can follow any edge in the mesh, not only upward to a
parent. A hop is billable because it carries your bytes, not because it owns your address.

## Status

**Prototype / integration.** The FIPS-local service and low-layer work are real prototypes. FIPS exit
nodes are being developed by **freaky (fr34aky)**. Upstream FIPS behaviour is not controlled by this
project, and no upstream changes are promised.

## What is still open

The FIPS-local service and the lab work are real. Beyond that:

- FIPS exit nodes that enforce per-user access, which is freaky's work
- a phone-based gateway, not just a phone client
- chained gates without NAT
- upstream conversations, without assuming they land

**Companion notes.** The paid-exit experiments — phones, ESP32s and keyless clients — are written up in
[*Paid exits*](https://felixfelix-bot.github.io/fips-paid-exit-thoughts/), especially
[interoperability](https://felixfelix-bot.github.io/fips-paid-exit-thoughts/interoperability.html).

## Get involved

- [`low-layer-tollgate-exploration`](https://github.com/c03rad0r/low-layer-tollgate-exploration) —
  evidence and design.
- [`fips`](https://github.com/jmcorgan/fips) — upstream.
- [freaky (fr34aky)](https://github.com/fr34aky) — exit nodes.
- [`tollgate-suite-wrt`](https://gitworkshop.dev/npub1hw6amg8p24ne08c9gdq8hhpqx0t0pwanpae9z25crn7m9uy7yarse465gr/relay.ngit.dev/tollgate-suite-wrt)
  and [`tollgate-fleet`](https://gitworkshop.dev/npub1hw6amg8p24ne08c9gdq8hhpqx0t0pwanpae9z25crn7m9uy7yarse465gr/relay.ngit.dev/tollgate-fleet)
  — Origami74's integrations.

Issues and questions: open one in the repo, or message the TollGate team on Nostr (`npub1zzt0d0s2f4lsanpd7nkjep5r79p7ljq7aw37eek64hf0ef6v0mxqgwljrv`, also in the [index](./index.md#how-we-work)).

---

[← Back to Thoughts](./index.md) · [Next: Low-layer TollGate under FIPS →](./low-layer-fips.md)
