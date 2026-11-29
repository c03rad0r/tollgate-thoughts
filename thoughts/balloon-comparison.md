---
title: "What does a balloon network compare to?"
description: "Cost per km², cost per Mbps, and why balloons buy surface rather than throughput."
status: "model"
date: 2026-11-29
---

# What does a balloon network compare to?

A cost model only means something next to the alternatives. This note puts balloons beside fibre,
fixed wireless, Starlink and satellite IoT on the two axes that decide the market: cost per km² and
cost per Mbps. They point in opposite directions, and that is the whole story.

## Two axes, one trade-off

A balloon is 2.6 Mbps over a 36,400 km² footprint. That density is not fixed: `k` bonded balloons
give `k × 2.6 Mbps` over the same ground, at `k ×` the cost. Matching Starlink's density over one
footprint would take roughly **280–2,800 bonded balloons** over it, which is the trade-off below in
concrete form.

That is why the area is cheap. At one balloon per footprint you are buying a large, thin sheet of
presence, and density is purchasable rather than free.

![Two stacked bar panels over the same seven technologies. Top: cost per km², where balloons have
the shortest bars. Bottom: cost per Mbps, where balloons have among the longest.](assets/balloon-area-vs-bits.png)

*Cost per unit, not a physical limit. Bonding adds capacity at proportional cost, so the balloon
point moves along the iso-cost line rather than across it. Iridium is worse than the courier on both
axes; nothing is cheap on both.*

| Technology | $/km² per year | $/Mbps per year |
|---|---:|---:|
| Fibre, urban | 20,000 | 1.5 |
| Fibre, rural | 2,000 | 6 |
| Fixed wireless | 500 | 22 |
| Starlink | 16 | 13–65 |
| Balloon, continuous 6° | 0.038 | 156,000 |
| Balloon courier, 300 km | 0.62 | 19,000 |
| Iridium | 1.6 | ~7,000,000 |

The balloon courier dominates Iridium on both axes. It is 25–400× cheaper per km² than Starlink and
300–12,000× dearer per Mbps. Neither dominates the other; they are selling different things.

## Two caveats on that table

The $/km² column depends entirely on the denominator. The courier's 0.62 uses the corridor it serves,
30,000 km²; divide by the globe instead and the same service becomes 0.00004. Every row in the table
would move by orders of magnitude under a different denominator, which is why the number is only
useful with the basis written next to it.

Iridium's $/Mbps is close to meaningless, because a 340-byte message does not have a bitrate. It is
there for order of magnitude, not precision.

## Aggregate capacity is not accessible capacity

In aggregate a 64,400-balloon fleet carries 167 Gbps. That sounds competitive until you notice that
no single user can reach more than 2.6 Mbps of it. Multipath bonding changes the shape: `k` balloons
give `k × 2.6 Mbps`, cost `k × $446`, and leave the cost per Mbps exactly where it was. Bonding buys
capacity and resilience; it does not buy cheaper bits.

The aggregate is real and inaccessible at the same time. That is what "thin" means.

## What this means

The product is not bandwidth. It is presence over area, sold in slices: a nonce, a header, a relay
sync, a settlement message. That is the traffic whose value per byte can justify the cost per
Mbps.

And it points at a business model rather than a technology: one gate, many buyers. A miner buys the
header path, a village buys the evening passes, a relay buys the sync window. None of them needs a
megabit. All of them need the link to be there when it matters.

## Assumptions

| Assumption | Value |
|---|---|
| Balloon capacity | 2.6 Mbps, bench-measured |
| Balloon footprint | 36,400 km² at 6° elevation |
| Balloon cost | $446 per balloon-year |
| Starlink density | 0.02–0.2 Mbps/km², shown as a range |
| Telco prices | published retail prices, not provider costs |
| Capacity figures | average delivered, not peak |

## What is still open

The comparison is arithmetic on published prices:

- Starlink per-beam capacity, if anyone has a reliable figure
- measured throughput at range, instead of the bench number
- bonding tests with real paths

## Get involved

- [What does a balloon network cost?](./balloon-cost-model.md) — the model behind these numbers.
- [Multi-WAN bonding](./multiwan-bonding.md) — why bonding changes capacity, not cost.
- [`make_cost_figures.py`](diagrams/make_cost_figures.py) — the figures, if you want to change an
  assumption and rerun them.

Issues and questions: open one in the repo, or message the TollGate team on Nostr (`npub1zzt0d0s2f4lsanpd7nkjep5r79p7ljq7aw37eek64hf0ef6v0mxqgwljrv`, also in the [index](./index.md#how-we-work)).

---

[← Back to Thoughts](./index.md) · [Next: How FIPS is useful to TollGate →](./fips-for-tollgate.md)
