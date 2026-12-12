---
title: "Paid bond peers: from one static server to a market"
description: "The MPTCP bond client can now list peers, rehome on health or price, buy a per-session Cashu credential, and discover bonding adverts. What is built, what is tested, and what still needs a live deployment."
status: "implemented / deployment pending"
date: 2026-12-12
---

# Paid bond peers: from one static server to a market

*2026-12-12 — client and server roles implemented; the live settlement and
transport adapters are still deployment-specific.*

## The problem with one bond server

A multi-WAN bond has one far end. If that server is down, misconfigured, or
charging too much, the bond is down or overpriced. Today that far end is also a
**credential relationship**: a Shadowsocks password copied into a config, with
no price, no meter, and no way to switch to a different operator.

That is a single point of failure at the commercial layer, not just the network
layer.

## What the client does now

The bond config accepts a peer list instead of a single server:

```jsonc
"peers": [
  {"id": "ams-1", "endpoint": "203.0.113.10:65101",
   "mint": "https://mint.example", "metric": "bytes",
   "price_per_step": 1, "step_size": 1048576},
  {"id": "fra-1", "endpoint": "203.0.113.11:65101",
   "mint": "https://mint.example", "metric": "bytes",
   "price_per_step": 2, "step_size": 1048576}
]
```

A pure selector ranks by operator priority, sats/GiB, and health, with
hysteresis, a cooldown, and an hourly cap. The rehomer probes the active peer,
switches on repeated failure or a failed session, and **restores the previous
peer if the new one does not come up**. Every switch is a new session; MPTCP
cannot migrate a live connection to a different server.

## The session, not the password

A peer with a mint and a price is paid. The client buys a Cashu token, POSTs it
to the peer's `:2121/` endpoint, and receives an **ephemeral Shadowsocks
password** in the session response. The password is cached until shortly before
expiry and never written to the config or a state file.

A definitive failure (transport error, non-2xx) returns the token to the wallet
or journals it for manual recovery. A 2xx without a credential is treated as
**ambiguous** and is not auto-redeemed, because the server may already have
spent the token.

## Discovery

The static list is the seed. Two sources add peers:

- **Nostr relays:** kind-10021 events carrying `capability=bonding`,
  `bonding=mptcp`, `endpoint`, and `accounting=tunnel-bytes`.
- **Direct advert URLs:** `GET` a peer's `:2121/` advert on a refresh interval.

A missing or unknown capability is **not** “bonding with defaults”; the advert
is rejected. A registry merges discovered peers with static seeds, overlays the
advertised price and mint, keeps a static seed credential, and expires stale
entries. Price and health ranking is the same path for both.

## The server side

The bonding server gets a small `:2121` service:

- accept a Cashu token;
- hand it to a **redeem adapter** (the TollGate ingress control plane or a
  wallet CLI);
- install the generated credential through a **credential adapter**
  (`ss-manager`, a per-session config, or WireGuard);
- return the allotment, an optional per-session endpoint/method, and the credential.

It owns the durable session journal: a pending row is written **before** the
redeem, the token is stored only as a hash, a duplicate token is idempotent, and
expiry removes the credential first and then marks the session expired.

The adapters are commands on purpose. The server role carries no wallet and no
transport-specific code; the control plane owns settlement and the data plane
owns the credential.

## What is tested

- Client: legacy-to-peer migration, ranking/hysteresis/cooldown/cap,
  failure-threshold failover, rollback, per-session credential/endpoint use, payment
  success/renewal/recovery/ambiguous-2xx, mixed paid/static routing, bonding-tag
  parsing and fail-closed, registry merge/expiry/overlay, advert signature
  validation, polling, and a full two-peer paid-switch/rollback test.
- Server: success/idempotency, 402 rejection, 502 backend failure,
  expiry/removal, duplicate-after-expiry, HTTP POST/GET, advert 503, and restart
  recovery.
- Go battery: all modules green with the race detector; the server's Python
  suite is green and the Ansible playbook passes `--syntax-check`.

## What is not tested / not included

- A live two-server deployment with a real mint and a real `ss-manager`
  credential adapter. The unit tests use fakes; that is the next step.
- Publishing/signing the kind-10021 advert. That belongs to the control plane
  or the operator; the service serves the file it is given.
- A built-in Cashu wallet on the bonding server. Settlement stays in the ingress
  control plane.
- A `bond status` / `bond switch` CLI. The state file, rehomer log, and session
  accounting are the current surface.

## Why this is the right shape

The protocol already has the role this needs: a TollGate that buys connectivity
from another TollGate. The bond server is that upstream. Making it payable with
the existing Cashu path turns a static credential relationship into a market:
peers can be discovered, compared, paid per session, and replaced when they
fail.

The honest claim is **resilient, pay-as-you-go multi-path**, not doubled
bandwidth. The bond still has one far end per session; rehoming means a new
session, with a short reconnect.

*Client: [#1305](https://github.com/OpenTollGate/tollgate-module-basic-go/pull/1305) ·
Server: [#2](https://github.com/felixfelix-bot/tg-mptcp-server/pull/2)*
