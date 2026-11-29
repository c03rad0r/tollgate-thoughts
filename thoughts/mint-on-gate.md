---
title: "Mint on the TollGate"
description: "Issuing megabytes on the router, sold for cash, so onboarding needs no wallet — with a voluntary swap to sats later."
status: "direction / early prototype"
date: 2026-11-28
---

# Mint on the TollGate

## What it is

A mint on the TollGate means running a Cashu mint on the router and issuing credits in megabytes or
minutes of access. The operator sells them for cash at the counter.

The buyer does not need a wallet, an app, an exchange account, or any understanding of Bitcoin. They
hand over money and get a voucher that buys transit.

## Why it matters: the funnel

Buying internet with ecash today means a chain of steps: open an account at a KYC exchange, buy
bitcoin, move it to Lightning, install a Cashu wallet, receive ecash, then find a gate that accepts
it. Every step loses people. The last one loses almost everyone, because it assumes all the earlier
ones succeeded.

A mint on the router collapses the whole path into one step. The operator is the mint and the
merchant. Cash in, megabytes out. Nobody has to be taught anything at the point of sale.

That is the adoption argument. It is not about fungibility. It is about how many things a person must
learn before their first working connection.

## The way out is voluntary

The vouchers are not a dead end, and that is what makes the onboarding argument safe.

[Granola](https://github.com/brenorb/granola) is a cross-mint atomic swap layer over Cashu: two
parties swap tokens from different mints, coordinated over Nostr, with the same hash locking both legs
so neither side can walk away with both. A holder who later wants sats instead of megabytes can swap
with someone who wants access. The operator never becomes a custodian of Bitcoin, and nobody has to
explain mints at the counter.

Granola is a testnet proof of concept today. This is a design direction, not a shipped settlement
path.

## What it is not

Not a bank and not a general-purpose mint. The operator holds no customer bitcoin. The float is
bounded by prepaid access the operator already sells, and the voucher is a claim on that access rather
than a claim on sats.

## Status

**Direction / early prototype.** The surrounding payment and gateway pieces exist. An on-router mint
with a clean operator and user experience is not delivered.

## What is still open

- mint state that survives a power cut and an upgrade
- an operator flow a non-technical person can finish, including cash handling
- a bounded float, with clear terms for outstanding vouchers
- the swap path once Granola leaves testnet

## Get involved

- [`tollgate-module-basic-go`](https://github.com/OpenTollGate/tollgate-module-basic-go) — the gate.
- [`cashubtc/cdk`](https://github.com/cashubtc/cdk) — the mint library.
- [Ritik's](https://github.com/Rits1272) [`tg-mint-orchestrator`](https://github.com/Rits1272/tg-mint-orchestrator) — per-operator mint deployment.
- [`granola`](https://github.com/brenorb/granola) — cross-mint swaps, testnet.
- If you have run a mint, the failure modes are the interesting part.

Issues and questions: open one in the repo, or message the TollGate team on Nostr (`npub1zzt0d0s2f4lsanpd7nkjep5r79p7ljq7aw37eek64hf0ef6v0mxqgwljrv`, also in the [index](./index.md#how-we-work)).

---

[← Back to Thoughts](./index.md) · [Next: Multi-WAN bonding →](./multiwan-bonding.md)
