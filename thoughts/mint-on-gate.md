---
title: "Mint on the TollGate"
description: "Issuing access credits on the router so neighbours can buy megabytes before they learn what ecash is."
status: "direction / early prototype"
date: 2026-11-28
---

# Mint on the TollGate

## What it is

A mint on the TollGate means running a Cashu mint on the router itself and issuing credits denominated
in **megabytes** or minutes of access. The operator is not issuing general-purpose money. They are
issuing a local claim on the service they already provide: “this voucher is worth this much transit.”

That distinction matters. A bandwidth voucher does not need to be backed by Lightning to be useful
inside one gate. It needs to be accepted by that gate and redeemable according to its rules. If the
holder later wants to sell it, transfer it, or use it across gates, they need a settlement network with
wider fungibility — Lightning and Bitcoin.

## What exists today

The idea is early. The current OpenWrt implementation can run the gate and handle payment flows, and
Cashu/CDK work is already part of the stack. Running a mint directly on a router, with a simple
operator experience and safe storage, is not a shipped feature.

The adoption logic is already visible: at events, the hardest part of onboarding is often not the
portal or the Wi-Fi. It is teaching someone what ecash is, where to get it, and why they should care.
A local mint lets the operator say “buy megabytes” first and explain the money layer later.

## Why it matters to TollGate and adoption

The first transaction should be as simple as buying a prepaid data voucher. A neighbour does not need
to understand mints, keys, or Lightning to buy access from a router. They need a QR code, a price, and
a working connection.

That lowers the barrier for the operator too. The operator can issue local credits without becoming a
custodian of Bitcoin or running a general-purpose financial service. The claim is scoped to the access
they sell. When users want to move value outside that relationship, the wider Bitcoin/Cashu ecosystem
takes over.

## Status

**Direction / early prototype.** The surrounding payment and gateway pieces exist, but an on-router
mint with a clean operator and user experience is not delivered. This is an adoption direction, not a
committed grant deliverable.

## What is still open

The surrounding payment pieces exist. The mint on the router does not:

- a mint with storage that survives a power cut
- an operator flow a non-technical person can finish
- a clear line between local credits and anything fungible
- settlement when the holder wants to leave

## Get involved

- [`tollgate-module-basic-go`](https://github.com/OpenTollGate/tollgate-module-basic-go) — the gate.
- [`cashubtc/cdk`](https://github.com/cashubtc/cdk) — the mint library.
- [Ritik's](https://github.com/Rits1272) [`tg-mint-orchestrator`](https://github.com/Rits1272/tg-mint-orchestrator) — per-operator mint deployment.
- If you have run a mint, the failure modes are the interesting part.

Issues and questions: open one in the repo, or message me on Nostr (`npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw`, also in the [index](./index.md#how-we-work)).

---

[← Back to Thoughts](./index.md) · [Next: Multi-WAN bonding →](./multiwan-bonding.md)
