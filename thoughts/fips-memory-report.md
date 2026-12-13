---
title: "FIPS 0.5.3 memory report: ~590 MB RSS and OOM on a 1 GB router"
description: "A focused report for the FIPS maintainer: RSS/Pss measurements, the session-table arithmetic, OOM traces, log signatures, and open questions. The broader deployment context is in the companion field report."
status: "field report / upstream evidence"
date: 2026-12-13
---

# FIPS 0.5.3 memory report

*2026-12-13 — the compact, FIPS-only version of the field report, prepared for
the [FIPS](https://github.com/jmcorgan/fips) maintainer. The broader report,
including deployment context and why this was not a separate proxy outage, is
[FIPS on a 1 GB router](./fips-mt6000-oom.md).*

## Summary

- **FIPS 0.5.3 (`f4a5b4a8e6`)** on a 1 GB GL-MT6000 grew to **~590 MB RSS**
  with only **three peers**.
- The documentation describes a **1024-session table at ~6.6 KB per entry** —
  about **7 MB**. The observed RSS is roughly **80×** that ceiling.
- The kernel OOM killer killed `fips` **twice in about three minutes**
  (`anon-rss:116224kB`).
- The growth looks like retention/allocation, not a limit-tuning problem.
- The daemon is now stopped and disabled on this router. The binary and config
  remain, so this is a workaround, not a fix.

## Environment

| Item | Value |
|---|---|
| Daemon | `fips 0.5.3`, revision `f4a5b4a8e6` |
| Target | `aarch64-unknown-linux-musl` |
| Device | GL-MT6000 (MediaTek Filogic), 1 GB RAM, no swap |
| OS | OpenMPTCProuter on OpenWrt, kernel 6.18.39 |
| Mesh | three configured peers, LAN rendezvous enabled |

## Measurements

A representative live sample from a peer node with the same build and three
peers:

```text
VmRSS      597,832 kB
Pss        596,013 kB
Anonymous  590,548 kB
VmData     672,084 kB
VmSize   1,924,788 kB
Threads           18
```

The MT6000 sample was lower only because it had just started (and was killed
before it could grow):

```text
Mem total     1,002,080 kB
Mem available    15,xxx kB
Swap                 0 kB
```

The OOM lines:

```text
Out of memory: Killed process ... (fips) ... anon-rss:116224kB
```

## Why ~590 MB is abnormal

The documented session ceiling is:

```text
1024 entries × ~6.6 KB ≈ 6.8 MB
```

Observed RSS is ~**590 MB**, about **80×** the documented ceiling. That is not
a matter of lowering `max_sessions` or `max_peers`; it points at state that is
not being released, or per-entry state much larger than documented, or growth
tied to handshake/epoch churn.

We did not have a heap profiler on the router. This is the observable shape, not
a claim about a specific allocation site.

## Log signatures

Two patterns repeated while the daemon was alive:

```text
FSP new-epoch ... promoting new session
lan: initiating handshake to discovered peer npub1ye3t...lm4a
```

The second repeated roughly every 30 seconds and never promoted that peer. A
peer that is discovered, dialled, and never promoted is a plausible source of
per-attempt state that is not reclaimed. We are not claiming that is the leak;
it is the pattern visible without a profiler.

## Reproduction

```sh
fips --version
free -m
cat /proc/$(pidof fips)/status | egrep 'VmRSS|VmData|VmSize|Threads'
cat /proc/$(pidof fips)/smaps_rollup
dmesg | grep -iE 'out of memory|killed process'
journalctl -u fips -n 200 --no-pager
```

Keep the raw config private: it contains the node nsec and peer identities.

## Current status

The router runs:

```sh
/etc/init.d/fips stop
/etc/init.d/fips disable
```

Read-back:

```text
no-fips-process
no-fips-autostart
Mem: 1,002,080 total, ~763,000 available
```

The binary, init script, `/etc/fips/fips.yaml`, key, and peer lists remain. A
package upgrade or a manual start can bring the daemon back; the device policy
keeps it stopped and disabled.

## Questions for upstream

1. Is ~590 MB with three peers a known retention/leak issue in 0.5.3?
2. Is `node.leaf_only` plus conservative limits (32 connections, 4 peers, 8
   links, 32 sessions; rekey 600 s / 1,000,000 messages) the intended
   small-node mode?
3. Is the repeated non-promoting LAN handshake expected to be bounded, or does
   it retain state per attempt?
4. What is the recommended way to capture a heap profile on a musl/aarch64
   OpenWrt build without swapping the device to death?

## What this report does not claim

- No heap profile or allocation trace; no claim about the exact leak site.
- Not a security advisory and not a remotely-triggerable DoS claim.
- No upstream issue or pull request was opened; this is an out-of-band report.
- The companion [field report](./fips-mt6000-oom.md) covers the deployment
  recommendations and the separate proxy outage that was **not** caused by
  FIPS.
