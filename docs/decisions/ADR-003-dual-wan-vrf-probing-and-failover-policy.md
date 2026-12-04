# ADR-003: Primary/Standby Dual-WAN Model, VRF-Isolated Probing, and Failover Policy

- **Status:** Agreed (Initial requirements approved; detailed state matrix and sampling window open)
- **Date:** 2026-11-30 (recorded in repository baseline 2026-12-04)

## Context

Each site has two independent ISP circuits with local Internet breakout for general Internet traffic and a secure overlay for corporate traffic. Failover must handle physical link loss, silent upstream ISP blackholes, and severe packet loss without flapping or false positives caused by probe leakage or single-endpoint outages.

## Decision

1. **Operating model:** Primary (`ISP1`) / Standby (`ISP2`) per site. Active/active load sharing is explicitly deferred until the primary/standby platform is verified.
2. **Initial failover & recovery policy (all timers in seconds):**
   - Physical interface down or confirmed upstream reachability loss: immediate handling (does not wait for packet-loss timer).
   - Packet loss degradation trigger: **greater than 50% packet loss sustained for 60 seconds** (exactly 50% does not trigger).
   - Recovery / failback hold-down timer: **300 seconds** of healthy primary behaviour before restoring traffic to ISP 1.
3. **Multi-signal health probing:**
   - Independent public ICMP IP probes: `1.1.1.1` (Cloudflare), `8.8.8.8` (Google), `9.9.9.9` (Quad9) — 2-of-3 quorum is currently proposed.
   - Controlled external HTTPS health endpoint hosted on **Cloudflare Workers (free tier)** to validate TCP, TLS handshake, and HTTPS application response separately from ICMP.
   - Failure of the controlled HTTPS endpoint alone must **never** trigger ISP failover (and Cloudflare DNS + Cloudflare Workers are not treated as independent providers).
4. **VRF-based probe isolation:** Separate per-ISP VRFs (e.g., `ISP1-VRF`, `ISP2-VRF`) isolate probe routing contexts so probes intended for ISP 1 can never silently fall back via ISP 2 (and vice versa). Each measurement must capture intended ISP/VRF and actual egress evidence.

## Open Items

- Exact probe frequency, rolling-window math, timeouts, and final quorum approval.
- Complete failure-classification decision matrix and flapping-link damping rules.
- Experimental verification proving VRF probe isolation cannot leak across transports under link failure.
