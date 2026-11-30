---
title: "Landing the OpenWrt feed"
description: "The feed exists; the remaining work is cleanup, a clean PR, and maintenance across the OpenWrt device zoo."
status: "packaging"
date: 2026-11-28
---

# Landing the OpenWrt feed

## What it is

An OpenWrt feed is how a package becomes installable on a normal OpenWrt router. Instead of asking a
user to fetch a release artifact from a Nostr event, the package is available through the package
manager: `apk add tollgate` on newer OpenWrt, `opkg install tollgate` on older systems.

That sounds like packaging detail. It is adoption infrastructure. If TollGate is not in the feed, every
new operator has to learn a non-standard install path before they can try the product.

## What exists today

We already distribute TollGate through NIP-94 events, the same mechanism Zapstore uses. That works,
but it creates friction because OpenWrt users expect the package manager. We also have a feed that we
used for the most recent release; it is functional but messy and needs cleanup before it can land
upstream.

A maintainer has offered to merge a clean pull request adding TollGate to their OpenWrt feed. The
remaining work is not a new feature. It is cleanup, review, and the patience to maintain the package
across the device matrix.

## Why it matters to TollGate and adoption

OpenWrt supports a huge zoo of router chips, radios and board layouts. Maintaining that compatibility
is exactly what OpenWrt does well. Once a package is in a feed, it is expected to work across many
devices without the TollGate maintainer manually testing every board.

That is the difference between “a release you can download” and “software a normal OpenWrt user can
install.” It also makes updates and dependency handling less bespoke, and it reduces the support burden
on the operator.

The same logic could later apply to FreeBSD and other router software, but OpenWrt is the first target
because that is where the current users and hardware are.

## Status

**Packaging.** The feed exists and the recent release used it. The upstream PR and cleanup are not
done. This is a concrete near-term maintenance task in the application.

## What is still open

The feed exists. Landing it is the work:

- a clean pull request against the feed
- the device matrix: which targets actually install
- package maintenance as OpenWrt moves
- whether NIP-94 stays as a second distribution channel

## Get involved

- [`FreedomTechFeed/packages`](https://github.com/FreedomTechFeed/packages) — the feed.
- [`tollgate-os`](https://github.com/OpenTollGate/tollgate-os) — the image builder.
- [`tollgate-module-basic-go`](https://github.com/OpenTollGate/tollgate-module-basic-go) — the
  package itself.
- Testing on a router you own is the most useful contribution here.

Issues and questions: open one in the repo, or message the TollGate team on Nostr (`npub1zzt0d0s2f4lsanpd7nkjep5r79p7ljq7aw37eek64hf0ef6v0mxqgwljrv`, also in the [index](./index.md#how-we-work)).

---

[← Back to Thoughts](./index.md) · [Next: Where a gate can run →](./where-a-gate-can-run.md)
