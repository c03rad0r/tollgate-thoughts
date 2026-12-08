---
title: "Always-working ingress"
description: "Port leases, DNS as a locator, and ingress tunnels that survive a broken bond."
status: "design / implementation started"
date: 2026-12-08
---

# Always-working ingress

Public ingress is the missing product in the TollGate stack. Egress gives a
device a public source address. Ingress gives the public a way *in*. The object
a customer buys is a **port lease**: a public IP, protocol and port or range,
mapped to an authorized device, with uniqueness, expiry, DNS and TLS, health, a
meter and a payment.

A FIPS exit, a WireGuard exit, and a bonding server are egress.
[micro-vpn-ansible](https://gitworkshop.dev/npub148alhgz53wvh3wgtj8fxpdz47fesn78eft2dsmq8xa68eq5uewks0nh5r8/relay.ngit.dev/micro-vpn-ansible),
SHC VPN, and a reverse proxy are ingress. Confusing them produces bad designs:
a FIPS exit cannot host content, and a bonding server cannot publish a port.

## The split: a core and profiles

The protocol work separates a transport-independent core — identity, provider,
service, endpoint, lease, quote and commit, meter, receipt, admission,
discovery — from profiles:

`l2-portal`, `upstream-peer`, `fips-exit`, `wireguard-exit`, `ingress`,
`direct-ingress`, `bonding-market`, `http-l402`.

TIP-01 and TIP-02 stay as the portal profile; `tollgate-net` stays as the
upstream-peer profile. Nothing is removed.

The two protocol drafts are
[#60](https://github.com/OpenTollGate/tollgate/pull/60) (common core and
profiles) and [#61](https://github.com/OpenTollGate/tollgate/pull/61) (public
ingress and port lease). Both are docs-only.

## Port leases

The lease is the missing object. It carries a public IP, protocol, port or
range, target, expiry, quota, DNS and TLS state, and health. It is unique per
`(public_ip, protocol, port/range)`.

The default is **shared IP with per-forward leases**, because it gives a
customer an arbitrary free port without a dedicated IP. A dedicated IP is a
premium tier: stronger isolation, reverse DNS, and no port competition with
anyone else. Both models fit the same lease object; the control plane enforces
uniqueness. That replaces micro-vpn's fixed 1000-port blocks and generalizes
SHC's per-forward model.

## DDNS is a locator, not a transport

DDNS updates the name when an address changes. It does not make a CGNAT host
reachable, and it does not repair a bond that is up but not forwarding.

- Direct public IPv4: DDNS plus a port forward and ACME DNS-01 is real ingress.
- Public IPv6: an AAAA record plus a firewall pinhole is real ingress, even
  behind CGNATv4.
- CGNAT or captive portal: DDNS can only point at a VPS, FIPS, or SHC ingress.
- Egress: DDNS cannot make the exit's source IP stable. That needs a provider
  floating IP or VIP.

The lease database is the source of truth; DNS is a projection. A reconciler
creates, updates and deletes records from lease lifecycle events, with an
ownership TXT so teardown survives a crash. TLS uses DNS-01 or a wildcard
certificate. PTR is only possible on dedicated IPs.

## Always-working ingress

The guarantee: public users reach the service whenever at least one egress
gateway and at least one ingress endpoint are healthy.

An ingress agent keeps independent tunnels to multiple ingress points in
different failure domains. The tunnels are normal client connections to public
endpoints, routed over whatever egress currently works — not pinned inside the
bond. If the bond fails, egress falls back to a direct gateway, the tunnel
reconnects, and ingress returns. Health checks probe the full path: public port,
ingress, tunnel, home service. DNS publishes the healthy set with a 30–60
second TTL. Direct public IPv4 or IPv6 at home is the last resort.

Egress and ingress are separate policy domains. They can share physical WANs,
but not a single default route or a single tunnel.

## Laptops and routers, one role

The GL-MT6000 is not required for bonding. A Linux laptop with multiple
USB-C or Thunderbolt Ethernet adapters can run the same proxy-terminated MPTCP
client as the router. x280 already has the stack: Ubuntu 24.04, kernel MPTCP
enabled, several `enx*` adapters, and `ss-local --mptcp`.

The caveat is physical: adapters on the same switch or ISP are one bottleneck,
not a bond. A Thunderbolt dock may share one upstream. Suspend, resume and
Wi-Fi roaming need a reconnect supervisor. Laptops are portable nodes, not
24/7 routers; the router remains the always-on node.

The implementation is one role for both platforms:
[`node_bond`](https://github.com/OpenTollGate/tollgate-ingress/tree/main/ansible/roles/node_bond).
It detects Debian or OpenWrt, installs the toolchain, registers one MPTCP
endpoint per uplink, adds per-source policy routes, and keeps the proxy
converged. Ubuntu uses systemd; OpenWrt uses procd and cron. The same POSIX
supervisor and the same `ss-local --mptcp` command run on both.

The current role exposes the bonded proxy as a local SOCKS listener. A
system-wide TUN or TPROXY steering adapter is the next step.

## Multi-provider bonding

Cashu makes paid bonding servers interchangeable at the entitlement layer, but
not at the data plane: each server terminates MPTCP and reassembles its own
session. Multiple providers give failover, not cross-server aggregation.

Resilience comes from a provider group: floating IP or VRRP for fast failover
within a provider; anycast for cross-provider ingress, where an ASN and IP
space exist; health-checked DNS or a rendezvous service as the universal tier.
Egress needs a stable source IP for allowlisting, so floating IP is the reliable
tier. Cross-provider anycast egress is harder because of NAT and return-path
symmetry.

Leases are tied to the service name or VIP, not a server. Receipts carry
`served_by`, and the group settles per serving provider. A failover must not
double-charge or invalidate a package.

## Cashu everywhere, one wire not everywhere

Cashu can pay for router access, bonding legs, egress data, ingress ports, and
top-ups. The TollGate wire cannot be the one protocol for all of it; a narrow
core plus profiles can.

## Status

**Design and first implementation.** The cross-platform `node_bond` role, the
plan and the contract tests are merged in
[`tollgate-ingress`](https://github.com/OpenTollGate/tollgate-ingress). The
control plane, DNS reconciler, FIPS and WireGuard ingress data planes, and the
Cashu entitlement are still open work. The supervisor was verified on x280:
two MPTCP endpoints, per-source rules, the main default route unchanged, and a
clean teardown. The full role still needs a real paid server and a measured
run.

## What is still open

- Apply `node_bond` with a real paid server and measure the subflows.
- Build the control plane: leases, quotes, meters, receipts, discovery.
- Implement the DNS reconciler and ACME DNS-01 lifecycle.
- Add the FIPS and WireGuard ingress data planes without changing FIPS core.
- Add the ConWrt `port_forward` and `paid_ingress` presets.
- Add the provider group and VIP tier, with per-provider settlement.
- E2-R and E5 before billing.

## Get involved

Start with the checklist in
[`docs/PLAN.md`](https://github.com/OpenTollGate/tollgate-ingress/blob/main/docs/PLAN.md).
The role is in
[`ansible/roles/node_bond`](https://github.com/OpenTollGate/tollgate-ingress/tree/main/ansible/roles/node_bond).
The bonding server is
[`tg-mptcp-server`](https://github.com/felixfelix-bot/tg-mptcp-server); the
router-side work is
[`mt6000-mptcp-bonding`](https://github.com/felixfelix-bot/mt6000-mptcp-bonding)
and
[`mt3000-multiwan-bonding`](https://github.com/c03rad0r/mt3000-multiwan-bonding).
The egress side is
[`fips-exit`](https://github.com/fr34aky/fips-exit) and
[`fips-exit-gate`](https://github.com/felixfelix-bot/fips-exit-gate).

The canonical long version is the
[blog post](https://github.com/OpenTollGate/tollgate-ingress/blob/main/docs/blog/2026-12-08-always-working-ingress.md).
