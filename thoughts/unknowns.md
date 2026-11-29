---
title: "What we still don't know"
description: "The assumptions behind the balloon numbers, ranked by what resolving each would change."
status: "model"
date: 2026-11-29
---

# What we still don't know

Every cost or capability claim in these notes is arithmetic on assumptions. This page lists the assumptions, what
each one moves, and the experiment that would settle it.

It is published because a list of unknowns is more useful shared: if one of these is your kind of
problem, the experiment is already described.

## How to read this

| Column | Meaning |
|---|---|
| **Moves** | the term in the model the unknown changes |
| **Current** | the number used today, and where it came from |
| **Sensitivity** | how much the answer moves if the unknown is wrong by a plausible amount |
| **Resolve by** | desk research, bench, ground range, flight, or pilot |
| **Tier** | 0–4, cheapest first |

Ranking is by `impact = sensitivity × uncertainty`, with binary go/no-go items promoted. A 4× cost
swing on an unmeasured number outranks a 5% refinement of a measured one.

## Ranked: what to resolve first

| # | ID | Unknown | Sensitivity | Tier |
|---|---|---|---|---|
| 1 | U9 | **Flight duration distribution** | 30→90 days is 3×; 90→365 is 4× | 0 |
| 2 | U8 | **Regulatory duty cycle and EIRP** (433 / 868 / 2.4) | 1% duty cycle turns 2.6 Mbps into 26 kbps | 0 |
| 3 | U1 | **Throughput and link closure at range** | 2.6 Mbps → 650 kbps is 4× capacity | 1–2 |
| 4 | U11 | **Contact window duration and frequency** | 30 min instead of 3 h is 6× less data per pass | 0–3 |
| 5 | U25 | **Willingness to pay and utilisation** | No baseline; decides viability | 4 |
| 6 | U20 | **Base station BOM** | 55% of a corridor bill; ±2× is ±27% total | 0 |
| 7 | U16 | **MPTCP aggregation over balloon-like paths** | `k` balloons may not give `k×` | 1–3 |
| 8 | U21 | **Unit cost at volume** | $110 → $74 is 33% | 0 |
| 9 | U18 | **Offline settlement across real gaps** | Correctness, not cost | 1–3 |
| 10 | U13 | **Recovery rate and launch labour** | ±20% of cost per flight | 3 |

## The register

### A. Physical and radio

| ID | Unknown | Moves | Current | Resolve by |
|---|---|---|---|---|
| U1 | Throughput as a function of range and SNR | capacity per balloon | 2.6 Mbps, bench only | attenuation sweep, then hilltop |
| U2 | Link-budget constant K (EIRP + gains − losses) | maximum range | assumed K = 40 dB at 868 MHz | 1–50 km LOS calibration |
| U3 | Ground-station gain at 0–6° elevation | K at long range | 10–15 dBi assumed for a 433 Yagi | datasheet + hilltop pattern check |
| U4 | Terrain and clutter loss at 1–3° over 100–400 km | effective horizon | none modelled | hilltop over water vs land |
| U5 | Balloon antenna pattern, orientation, polarisation | link margin variance | 0–2.15 dBi, unspecified part | flight telemetry |
| U6 | Doppler and frequency offset at FLRC rates | packet error rate | not modelled | bench emulation, then long link |
| U7 | Noise floor at altitude and at the site | usable rate | not measured | site survey + flight logging |
| U8 | Duty cycle and permitted EIRP | effective capacity | 1% at 863–870 assumed, unverified | ERC 70-03 Annex 1, then measurement |

### B. Balloon operations

| ID | Unknown | Moves | Current | Resolve by |
|---|---|---|---|---|
| U9 | Flight duration distribution | annual cost (×3–12) | 90 days nominal | SondeHub / APRS flight logs |
| U10 | Drift speed and altitude stability | contact window | 100 km/h assumed | same logs |
| U11 | Contact window length and frequency at a fixed site | data per pass, revisit | 3 h per pass assumed | logs + one flight |
| U12 | Achievable launch rate and labour per flight | replacement cost | 30 min labour assumed | 10 flights, timed |
| U13 | Tracker recovery rate | cost per flight (~20%) | 30% assumed | 10 flights |
| U14 | Night power budget and thermal survival | flight duration | bench only | chamber + flight |
| U15 | Failure-mode distribution (pop, GPS, power, firmware) | duration and ops cost | unknown | flight logs |

### C. Network and protocol

| ID | Unknown | Moves | Current | Resolve by |
|---|---|---|---|---|
| U16 | MPTCP aggregation over intermittent, high-RTT, lossy paths | whether `k` balloons give `k×` | assumed yes | `netem`, then flight |
| U17 | FIPS behaviour at long RTT and loss (rekey, timeouts, convergence) | usability | lab-local only | emulation + field |
| U18 | Offline settlement correctness across real gaps | payment correctness | host-tested with forced gaps | radio loop with gaps |
| U19 | Handover between balloons and path selection | session continuity | not designed | lab with two nodes |

### D. Cost and supply

| ID | Unknown | Moves | Current | Resolve by |
|---|---|---|---|---|
| U20 | Base station BOM | 55% of corridor cost | €200–500, provisional | quotes against the frozen design |
| U21 | Unit cost at volume | 33% | $110 small batch; $74 modelled at 260k/yr | supplier quotes at 100 / 1,000 |
| U22 | Site costs: mast, power, backhaul, permits | excluded line | excluded | one real site quote |
| U23 | Helium price and supply at scale | 29% of flight cost | €28 per flight | supplier quotes |
| U24 | Operations labour per flight | ~15% of flight cost | €15 assumed | 10 flights, timed |

### E. Demand and economics

| ID | Unknown | Moves | Current | Resolve by |
|---|---|---|---|---|
| U25 | Willingness to pay per device or per byte | revenue | unknown | pilot, interviews |
| U26 | Utilisation: users per link | cost per user | 50–500 assumed in examples | pilot |
| U27 | Miner demand at remote sites and the cost of alternatives | the miner case | break-even modelled at 3–19 PH/s | 3–5 operator interviews |
| U28 | Revenue split among hops | operator incentive | not decided | design + pilot |

### F. Comparison inputs

| ID | Unknown | Moves | Current | Resolve by |
|---|---|---|---|---|
| U29 | Starlink per-beam capacity and density | the comparison chart | 0.02–0.2 Mbps/km², a range | FCC filings, public measurements |
| U30 | Fibre and WISP cost-per-km² basis | the comparison chart | national averages | national statistics |

### G. Mint on the router

| ID | Unknown | Moves | Current | Resolve by |
|---|---|---|---|---|
| U31 | Mint durability across power loss and upgrade | whether cash sales are safe | not implemented | one router mint, power-cut and upgrade tests |
| U32 | Bounded float and voucher terms | how much cash can be taken before the operator is a custodian | no policy | design + one pilot |

## Sensitivity notes

The model is `annual cost = fleet × (365 ÷ duration) × cost per flight`, plus stations.

| Lever | Change | Effect on annual cost |
|---|---|---|
| Flight duration | 30 → 90 days | ÷3 |
| Flight duration | 90 → 365 days | ÷4 |
| Footprint radius | 6° (108 km) → 3° (189 km) | footprint ×3, fleet ÷3 |
| Revisit interval | 3 days → daily | fleet ×3 |
| Base station | €200–500 → 2× | +27% on a 1,000 km chain |
| Unit cost | $110 → $74 | −33% |
| Duty cycle | 1% at 868 MHz | 2.6 Mbps → 26 kbps effective |
| Throughput at range | 2.6 → 0.65 Mbps | capacity ÷4, cost per Mbps ×4 |

## Experiment plan

### Tier 0 — desk research, days, no hardware

- Read ERC Recommendation 70-03 Annex 1 for 433 MHz, 868 MHz and 2.4 GHz: duty cycle, EIRP, LBT/AFA
  conditions. **Closes U8 or bounds it.**
- Mine public pico-balloon flight logs (SondeHub, APRS) for duration, drift speed and altitude
  distributions. **May close U9 and U10 without flying.**
- Get quotes for the frozen base-station BOM, for 100 and 1,000 flight units, and for helium.
  **Bounds U20, U21, U23.**
- Collect public Starlink capacity figures. **Bounds U29.**

### Tier 1 — bench, days

- Conducted attenuation sweep: throughput against SNR, per FLRC mode. **Bounds U1.**
- `netem` MPTCP: 300 ms RTT, 30% loss, intermittent paths. **Answers U16 for emulated conditions.**
- FIPS over the same links, including rekey and route convergence. **Bounds U17.**

### Tier 2 — ground range, weeks

- Two stations at 1–50 km, clear line of sight: calibrate K, measure throughput against distance.
  **Bounds U2 and U1.**
- Hilltop or mast at 50–150 km, low elevation, over water and over land. **Bounds U3 and U4**, which
  is most of the 300 km claim, without a flight.

### Tier 3 — flight, months

- One instrumented flight: contact windows, throughput at altitude, power and thermal. **Bounds U5,
  U11, U14, U15.**
- Ten flights: duration distribution, recovery rate, labour. **Closes U9, U12, U13** if the
  community logs have not already.

### Tier 4 — pilot, months

- One paid deployment, ideally a miner or a village: willingness to pay, utilisation, revenue split.
  **Bounds U25, U26, U27, U28.**

## What would change the conclusion

- **Median flight duration under 45 days** — annual cost more than doubles; the courier stops being
  hobby-priced.
- **1% duty cycle at 868 MHz** — sub-GHz data becomes impractical, the design moves to 2.4 GHz, and
  the usable range roughly halves.
- **Throughput below 650 kbps at 300 km** — capacity per balloon falls 4×, and every density and
  cost-per-Mbps figure moves with it.
- **MPTCP does not aggregate over intermittent paths** — the bonding argument collapses, and with it
  the "buy density with more balloons" answer.
- **Willingness to pay below roughly $50 per device-year** — the courier needs a large user base per
  link to cover its stations.

## Already flagged in `balloon-fresh`

The repo already tags claims `SOURCED`, `COMPUTED` or `TODO(unverified)`. These are the entries that
land in this register:

| File | Flag |
|---|---|
| `docs/LINK-BUDGET-LICENCE-EXEMPT.md` | exact 2.4 GHz duty-cycle / LBT / AFA condition for wideband data — `TODO(unverified)` |
| `docs/LINK-BUDGET-LICENCE-EXEMPT.md` | exact SRD duty-cycle ceiling in ERC 70-03 Annex 1 — `TODO(unverified)` |
| `docs/LINK-BUDGET-LICENCE-EXEMPT.md` | balloon 433 MHz antenna gain, unspecified part — `TODO(unverified)` |
| `docs/2G4-LINK-BUDGET-ANALYSIS.md` | EU duty cycle 1% at 863–870 MHz versus none in most sub-bands |
| `docs/RANGE-TEST-PLAN.md` | range tests planned outside EU SRD; legality is the operator's call |
| `docs/POWER-BUDGET-V9-D2BE.md` | power budget valid only while firmware enforces the TDM duty-cycle assumptions |

## How to help

- **Desk research** — reading a standard, mining public flight logs, collecting quotes. No hardware.
- **Bench** — attenuation sweeps, `netem`, FIPS under latency and loss.
- **RF and hilltop** — the range campaign, the highest-value experiment here.
- **Flight operations** — launch, tracking and recovery.
- **A customer** — one paid deployment, for the willingness-to-pay question no experiment can answer.

This page is updated as experiments land. An entry is only marked resolved with a measurement or a
cited source.

---

[← Back to Thoughts](./index.md)
