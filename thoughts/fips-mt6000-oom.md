---
title: "FIPS 0.5.3 on a 1 GB router: ~590 MB RSS, OOM, and what to run instead"
description: "A field report: FIPS 0.5.3 grew to ~590 MB with three peers and was OOM-killed on a 1 GB GL-MT6000. The documented session table is ~7 MB, so this looks like retention, not limits. What we measured, what we changed, and what we still need from upstream."
status: "field report / upstream evidence"
date: 2026-12-12
---

# FIPS 0.5.3 on a 1 GB router: ~590 MB RSS, OOM, and what to run instead

*2026-12-12 — a field report for the [FIPS](https://github.com/jmcorgan/fips)
maintainers and for anyone running a full FIPS node on a small router. No
upstream issue was opened; this is the evidence bundle for the maintainer.*

*A compact, FIPS-only version of this report for the maintainer is
[FIPS 0.5.3 memory report](./fips-memory-report.md).*

## What this is not

This is **not** the cause of a recent internet outage on the same router.

The outage was an OpenMPTCProuter/Shadowsocks 2022 problem: the client held a
bare server PSK instead of the SIP022 multi-user `serverPSK:userPSK`, and a
second WAN (`lan3`, the NR7101) had carrier but no internet and was briefly
preferred. That is documented separately. FIPS was already stopped when those
symptoms appeared, and the router had ~760 MB available.

The two issues are independent. Keeping them separate matters: a memory bug
and a proxy-auth bug produce similar-looking "the LAN has no internet" reports,
and conflating them sends everyone to the wrong layer.

## Environment

| Item | Value |
|---|---|
| Daemon | `fips 0.5.3`, revision `f4a5b4a8e6` |
| Target | `aarch64-unknown-linux-musl` |
| Device | GL-MT6000 (MediaTek Filogic), 1 GB RAM, no swap |
| OS | OpenMPTCProuter on OpenWrt, kernel 6.18 series |
| Mesh | three configured peers, LAN rendezvous enabled |
| Co-resident | OpenMPTCProuter, Shadowsocks, mqvpn, unbound, ~20 trackers, TollGate |

The co-resident load is part of the context, not an excuse: a 1 GB router is
already spending a large share of its RAM before FIPS starts.

## Symptoms

- `MemAvailable` fell to **15 MB**; load average reached **~39**; CPU sat at
  **~94 % `sys`**.
- The kernel OOM killer killed `fips` **twice in about three minutes**
  (`anon-rss:116224kB` in the trace).
- Throughput on the LAN collapsed while ping still worked. That is the classic
  "the data plane forwards, but everything userspace is starving" shape.
- `fips` restarted and repeated the same growth.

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

## Why ~590 MB is abnormal

The daemon documents a session table capped at **1024 entries**, at roughly
**6.6 KB per entry**:

```text
1024 × 6.6 KB ≈ 6.8 MB
```

Observed RSS is ~**590 MB**, which is roughly **80×** the documented ceiling.
That is not a limit-tuning problem. It is a retention or allocation problem:
either sessions are not being released, or per-session state is much larger than
the documented shape, or something else on the heap grows with peer/handshake
churn.

We did not have a debug allocator or a heap profile on the router (a 1 GB musl
device is not a good place to run one), so we are reporting the observable
shape rather than claiming a specific allocation site.

## Log signatures

Two patterns repeated while the daemon was alive:

```text
FSP new-epoch ... promoting new session
lan: initiating handshake to discovered peer npub1ye3t...lm4a
```

The second line repeated roughly every 30 seconds and never promoted that peer.
A peer that is discovered, dialled, and never promoted is a plausible source of
per-attempt state that is not reclaimed. We are not claiming that is the leak;
it is the pattern we could see without a profiler.

## What we changed

The router is a gateway, not a datacentre. We stopped and disabled the daemon:

```sh
/etc/init.d/fips stop
/etc/init.d/fips disable
```

Read-back after the change:

```text
no-fips-process
no-fips-autostart
Mem: 1,002,080 total, ~763,000 available
```

The rest of the mesh still covers `.fips` through the LAN nodes, and the
router's management path is unaffected.

**Disabling is not removal.** The binary (`/usr/bin/fips`), the init script, the
config (`/etc/fips/fips.yaml`), the key, and the peer allow/deny lists remain on
the device. A package upgrade or a manual start can bring the daemon back. Our
device policy keeps it stopped and disabled; an operator who only runs the stop
command once should expect it to return.

## What we recommend for 1 GB nodes

1. **Do not run a full routing/gateway FIPS node on a 1 GB router.** Even a
   fixed 100–200 MB daemon is a large share of the box.
2. **If FIPS must stay, run a leaf-only canary:**
   - `node.leaf_only: true` (no forwarding, no routing tree);
   - no TUN, no DNS responder, no LAN gateway;
   - one peer, no LAN/Nostr discovery unless needed;
   - conservative limits: 32 connections, 4 peers, 8 links, 32 sessions;
   - rekey at 600 s / 1,000,000 messages;
   - sample RSS for 24 h and stop if it exceeds ~150 MB or OOMs.
3. **Move the gateway to a LAN host.** An always-on host with 8–16 GB can run
   the full daemon and a separate `fips-gateway`; the router stays a router.
4. **Or use microfips** on a microcontroller if the goal is a leaf presence, not
   a gateway. It is a different architecture (no routing tree, no TUN/DNS
   gateway, static buffers), which is why it fits where the full daemon does
   not.
5. **If the daemon stays on a small node, add a daily restart** as a leak
   stopgap, and verify the mesh reconnects. That is a workaround, not a fix.

## What we still need from upstream

- Is the ~590 MB with three peers a known retention/leak issue in 0.5.3?
- Is `node.leaf_only` plus the limits above the intended small-node mode, or is
  there a different supported shape?
- Is the repeated non-promoting LAN handshake expected to be bounded, or does it
  retain state per attempt?
- What is the recommended way to capture a heap profile on a musl/aarch64
  OpenWrt build without swapping the device to death?

## Appendix — sanitized reproduction

```sh
fips --version
free -m
cat /proc/$(pidof fips)/status | egrep 'VmRSS|VmData|VmSize|Threads'
cat /proc/$(pidof fips)/smaps_rollup
dmesg | grep -iE 'out of memory|killed process'
journalctl -u fips -n 200 --no-pager
```

Keep the raw config private: it contains the node nsec and peer identities.
Publish only the version, platform, RSS/Pss, OOM trace, and redacted log lines.

## What is still open

- A heap profile or allocation trace from a build with symbols.
- A 24 h RSS series on a leaf-only configuration, to separate "full node" from
  "any node".
- Whether the growth is per-peer, per-session, or per-handshake-attempt.
- Whether a newer revision already bounds it.

Until one of those is answered, the safe default for a 1 GB router is: **do not
run the full daemon there.**
