---
title: "What does a balloon network cost?"
description: "The annual cost of spanning a corridor, a country or the globe, as a function of flight duration, range, revisit interval and production volume."
status: "model"
date: 2026-11-28
---

# What does a balloon network cost?

A balloon network is not one product with one price. It is a trade between how much ground you
cover, how often someone must be reachable, how long a balloon stays up, how far one balloon can
see, and how many units you build. This note turns that trade into arithmetic.

## This is not a new idea

Pico balloons are a long-running amateur practice: Mylar envelopes of a few grams, floating at 10–18
km, tracked over amateur radio, sometimes circling the globe. The trackers are public and live —
[SondeHub](https://amateur.sondehub.org), [habhub](https://habhub.org), [aprs.fi](https://aprs.fi) —
and any of them shows current flights without an account.

![Two green circuit boards side by side. Left, the underside with pads and vias. Right, the
component side with an RF module, an ESP32 module and headers.](assets/balloon-boards.jpg)

*Our v10 boards as delivered: five partially populated prototypes, not flight-qualified hardware.*

![A small white balloon high in a clear blue sky.](assets/high-altitude-balloon.jpg)

*An amateur high-altitude balloon above Itajubá, Brazil. A pico payload is smaller still. Photo:
Py4nf, CC BY 4.0.*

What is new here is not the balloon. It is charging for the link.

## The equation

```
annual cost = balloons × (365 ÷ flight duration) × cost per flight
            + base stations × (cost per station ÷ station life)
            + operations
```

## Cost per flight

| Item | EUR |
|---|---:|
| Radio, MCU, PCB, GPS, solar and power | 40 |
| Envelope (from a 10-pack) | 11 |
| Helium | 28 |
| Sealer, tape, consumables | 3 |
| Launch labour, 30 min | 15 |
| **Total** | **~97** |

That is **$110 per flight**, or about **$90** with 30% tracker recovery. At a 90-day flight,
**$446 per balloon-year**. Helium is 29% and does not get cheaper with volume.

## What volume actually changes

PCB fabrication is priced by area times quantity, but the headline prices at five and ten boards are
promotional. The repo measured the real structure: a 4-layer board at quantity 5 costs **$8.00** if
its largest dimension is 102 mm or less, and **$31.50–31.60** at 102.5 mm. A $23.60 step, for one
millimetre. One captured order also carried **$23.21 of shipping on $13.30 of boards**.

For our 0.4 mm solar connector, per-board cost *falls* with quantity, because the $18.80 ENIG charge
is per order rather than per board:

| Boards | Per board |
|---:|---:|
| 5 | $4.43 |
| 10 | $2.65 |
| 30 | $1.99 |
| 100 | $1.55 |

![Line chart. Fabrication only rises from a promotional $0.40 per board at five to a flat $1.09 at
thirty and beyond. With ENIG and SS24, per-board falls from $4.43 to $1.55.](assets/balloon-batch-cost.png)

*The fixed charge amortises. The fabrication rate underneath is flat at about $1.09.*

So volume helps by amortising fixed fees, not by giving a steep unit discount, and above thirty
boards the fabrication rate does not move. At $1.55 the board is under 2% of the $110 flight: helium
and components set the price, not how many boards you order.

Base stations will carry the same per-order fixed fees.

## Corridors: cheap balloons, expensive sites

A daisy chain is ground links along a route, with balloons bridging the gaps. A balloon crosses the
route once per orbit:

```
balloons ≈ chain length ÷ (drift speed × revisit interval)
```

![Line chart of annual cost against chain length. A 1,000 km chain with a three-day pass costs $450
for one balloon; with base stations it is about $1,000.](assets/balloon-corridor-cost.png)

*Balloon cost only. A 1,000 km chain with a three-day pass is one balloon and $450 a year.*

Then add the ground segment. Stations 150 km apart at **€200–500** with a five-year life give seven
stations on 1,000 km: about **$540 a year**, nearly doubling the total to **~$990**. The equator
needs 267 stations and lands near **$23,000**, of which the balloons are $2,700.

The station figure is provisional. The design is frozen at receive-chain level
([`BASE-STATION-PCBA-D14-FREEZE.md`](https://github.com/felixfelix-bot/balloon-fresh/blob/main/docs/BASE-STATION-PCBA-D14-FREEZE.md)),
nothing is built, and there is no final BOM. If the v1 receive chain is what ships, €200–500 is more
likely a floor than a midpoint.

![Stacked bar: base stations 55%, balloon hardware 24%, helium 13%, labour 8%.](assets/balloon-cost-breakdown.png)

*The sites cost more than everything that flies.*

## Regions: you cannot buy a country

A ground track is a line, not a disc. A corridor is served by tracks that cross it; a country only by
tracks that happen to fall inside. With free drift you cannot aim, so the fleet covers the globe
whether or not you care about the rest of it.

![Two panels. Top: annual cost against area. A steered fleet rises from $450 for Northern Ireland to
$29 million for the globe; a free-drifting fleet costs $2.2M at the horizon, $9.3M at 3° and $28.7M
at 6°, whatever the target area.](assets/balloon-area-cost.png)

*The green curve is what people imagine. The amber lines are what free drift delivers.*

At 99% coverage and a 6° footprint, free drift needs **64,400 balloons and $28.7 million a year** —
for Northern Ireland, for France, or for the planet. Steered, Northern Ireland is **$794**, France
**$31,100**, Europe **$574,000**. The gap is the value of station-keeping, which pico balloons do not
have.

## The balloon keeps earning when it drifts

That sounds like bad news for the operator. It is not, because coverage and revenue are different
questions.

A TollGate seller prices access in bytes or minutes and is paid in ecash to its own key. Nothing
depends on where the balloon is, whose land it is over, or whether the operator has a local company.
A balloon that drifts out of your village is not a stranded asset; it is a seller that moved to a
new market with the same key. The low-layer work already supports this: a prepaid account keyed by
npub, ecash accepted offline with bounded exposure, settlement when the next link appears.

The limit is demand, not reach. A balloon over ocean or empty land earns nothing, so revenue tracks
the traffic under its track while cost tracks the fleet. That asymmetry is the case for
delay-tolerant, high-value traffic rather than mass-market access.

## Flight duration is the lever

![Line chart of annual cost against flight duration for fleets of one, 186 and 4,881
balloons.](assets/balloon-duration-lever.png)

*Doubling flight time halves annual cost. Nothing else in the model scales this cleanly.*

Thirty days costs $1,340 for one balloon, ninety days $450, a year $110. Endurance is the only
variable that improves every tier at once.

## What $1,000 buys

![Grouped bars. For a three-day pass, $1,000 covers 16,128 km of balloons only or 1,738 km with
stations; daily 5,376 or 1,430 km; continuous 483 or 387 km.](assets/balloon-budget.png)

*Once the stations are included, the revisit interval barely matters: the sites dominate.*

## What this means

The cost model points at a courier, not a broadband layer. Continuous coverage of a country costs
what continuous coverage of the planet costs, because a free-drifting fleet cannot be aimed. A
corridor with delay tolerance costs a few thousand a year, and once the base stations are counted,
the sites rather than the balloons dominate the bill.

Whether that is worth paying depends on what the link is compared to. That is the next note.

## Assumptions

| Assumption | Value |
|---|---|
| Altitude | 12 km |
| Ground track | 100 km/h, free-floating, no station-keeping |
| Footprint radii | 391 km at the horizon, 189 km at 3°, 108 km at 6° |
| Cost per flight | $110 (≈€97 BOM plus labour); $90 with 30% recovery |
| Flight duration | 90 days nominal; 30 and 365 in the sensitivity |
| Base station | $385 capex, 150 km spacing, 5-year life — **provisional, not built** |
| Coverage target | 99%, `−ln(0.01) × Earth ÷ footprint` |
| Currency | USD; BOM figures in EUR at roughly 1.1 |

Excluded: site acquisition, backhaul, regulatory work, insurance, recovery logistics, helium supply
risk, and the failure modes a real flight programme discovers.

## What is still open

These are first-order numbers with stated assumptions:

- real supplier quotes at volume, instead of modelled unit costs
- a base-station BOM once the design is built
- recovery and failure data from actual flights
- measured long-range throughput to replace the bench figure

## Get involved

- [`BOM.md`](https://github.com/felixfelix-bot/balloon-fresh/blob/main/bom/BOM.md) — the bill of
  materials these numbers come from.
- [`model_bare_board_cost.py`](https://github.com/felixfelix-bot/balloon-fresh/blob/main/docs/analysis/board-cost-scaling/model_bare_board_cost.py)
  — the board-cost model.
- [`BASE-STATION-PCBA-D14-FREEZE.md`](https://github.com/felixfelix-bot/balloon-fresh/blob/main/docs/BASE-STATION-PCBA-D14-FREEZE.md)
  — the base station, frozen but unbuilt.
- If you have supplier pricing or flight data, that is the missing input.

Issues and questions: open one in the repo, or message the TollGate team on Nostr (`npub1zzt0d0s2f4lsanpd7nkjep5r79p7ljq7aw37eek64hf0ef6v0mxqgwljrv`, also in the [index](./index.md#how-we-work)).

---

[← Back to Thoughts](./index.md) · [Next: What does a balloon network compare to? →](./balloon-comparison.md)
