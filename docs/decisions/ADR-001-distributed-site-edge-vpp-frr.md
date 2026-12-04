# ADR-001: Distributed Site-Autonomous WAN Edge Using VPP and FRRouting

- **Status:** Agreed (Architecture approved; implementation and FRR–VPP sync validation pending)
- **Date:** 2026-11-29 (recorded in repository baseline 2026-12-04)

## Context

Each enterprise site (HQ and three branches) requires high-performance packet forwarding across dual ISP transports, dynamic routing, local Internet breakout, and automated failover without depending on a central controller or NMS.

## Decision

1. **Distributed local autonomy:** Each site runs its own independent WAN edge and local control/decision stack. Loss of connectivity to the central NMS (or any future orchestrator) must never interrupt packet forwarding or local WAN failover.
2. **FD.io VPP** is selected as the site data plane / packet-forwarding engine. VPP owns forwarding state and interfaces; it does not decide failover policy.
3. **FRRouting (FRR)** is selected as the routing control plane (with BGP as the current routing protocol candidate).
4. **Controlled integration services:** Separate logical VPP and FRR integration adapters mediate all operational changes and state verification from the Decision Engine. The management portal never invokes unrestricted OS shell commands.
5. **Central orchestration deferred:** Multi-site central orchestration is deferred until the four-site locally autonomous platform is working and verified.

## Consequences & Open Items

- **Critical integration requirement:** Installing VPP and FRR side-by-side does **not** automatically synchronise routing tables into VPP's FIB. A supported route/FIB synchronisation mechanism (with `linux-cp` + `linux-nl` as the leading candidate) must be investigated, tested, and verified before declaring Stage 3 complete.
- Command acknowledgements are never treated as proof of change; actual VPP forwarding state and FRR routing state must be queried and verified after every operation.
- BGP peering topology, addressing plan, and inter-site overlay encryption remain open for detailed design.
