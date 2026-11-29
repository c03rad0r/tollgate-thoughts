---
title: "SparsePool, nonces and Bitcoin synergies"
description: "A nonce is a bearer instrument; a miner needs very little data to produce useful work and pay for connectivity."
status: "external prototype"
date: 2026-11-28
---

# SparsePool, nonces and Bitcoin synergies

## What it is

SparsePool starts from a simple observation: a Bitcoin nonce is a bearer instrument. If I produce a
valid nonce and give it to a pool, the pool can pay me for it. The miner does not need an account at
the pool, a Lightning channel, or a local bank. It needs enough information to produce useful work.

The minimum is small. Given the latest block hash, a miner can build its own template with no
transactions and mine against it. That template is not the most profitable one, but the work is real
and can be monetised. SparsePool explores how little connectivity a miner needs to turn electricity
into a payment for access.

## What exists today

SparsePool was built by **Amperstrand (DNS4SATs)**, a TollGate contributor. It is an external project,
not a TollGate feature. The prototype shows the shape of the idea: a miner can be useful with a block
hash and a local template, rather than a full node connection or a continuous pool session.

The same idea connects to ehash and to the balloon work. ehash turns hash rate into vouchers that can
be spent on connectivity. A balloon can carry the latest block hash and receive nonces across a long
distance. Both rely on the same property: the data a miner needs is tiny, and the value per byte is
high.

## Why it matters to TollGate and Bitcoin

For TollGate, this is a path to paying for connectivity with something other than existing ecash. A
person with a miner and electricity can participate without first learning about mints and wallets.
That lowers the onboarding barrier in exactly the places where a normal payment rail is hardest.

For Bitcoin, it decentralises the point of entry. Miners can produce useful work with less
infrastructure, and the pool does not need to be the only party that knows the template. It also makes
stranded energy and intermittent connectivity more useful, because the miner can work offline and
settle later.

## Status

**External prototype.** SparsePool is a real community project and a real research direction. It is not
a shipped TollGate feature, and it is not part of the TollGate roadmap.

## What is still open

SparsePool is Amperstrand's project, and it is early:

- a public write-up, so the idea is checkable rather than described
- accounting that turns nonces into a spendable balance without a pool account
- a real long-range link carrying a block hash
- a miner that can start from a cached header and settle when the link returns

## Get involved

- [Amperstrand (DNS4SATs)](https://github.com/Amperstrand) — SparsePool. This is his work, not
  mine; ask him where help is useful.
- [`tollgate`](https://github.com/OpenTollGate/tollgate) — the protocol the payment side would use.
- [`bitaxe`](https://github.com/skot/bitaxe) — the hardware this would run on.
- If you run a pool or a miner, a critique of the accounting is as useful as code.

Issues and questions: open one in the repo, or message the TollGate team on Nostr (`npub1zzt0d0s2f4lsanpd7nkjep5r79p7ljq7aw37eek64hf0ef6v0mxqgwljrv`, also in the [index](./index.md#how-we-work)).

---

[← Back to Thoughts](./index.md) · [Next: Balloons and Bitcoin →](./balloons-bitcoin.md)
