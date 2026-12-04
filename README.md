# Enterprise SD-WAN Platform (Open Networking WAN Edge & Automated Failover)

> **Project scope & accuracy notice:** This is an independently designed, open-source **SD-WAN-style enterprise WAN platform** built from scratch for hands-on network systems engineering. It is **not** a commercial SD-WAN product deployment. No capability is marked *Verified* until implemented, tested, and backed by recorded output in this repository.

## Overview

This project builds a modular, site-autonomous enterprise WAN edge platform starting with a **single-site, dual-WAN MVP** and scaling toward a **four-site enterprise topology** (1 Headquarters + 3 Branches, 2 independent ISP connections per site, local Internet breakout, and encrypted corporate overlay).

Rather than configuring static routers in a monolithic script, the architecture enforces strict separation between **packet forwarding**, **dynamic routing**, **transport health evidence**, **failover policy decisions**, **independent supervision**, and **operational visibility**.

## Logical Site Architecture

```mermaid
flowchart TB
    subgraph SITE["Independent Site WAN Edge (Local Autonomy)"]
        ISP1["Primary ISP (ISP1)"]
        ISP2["Standby ISP (ISP2)"]

        VPP["VPP — Data Plane / Packet Forwarding"]
        FRR["FRRouting — Routing Control Plane"]

        HMS["Health Monitoring Service (HMS)"]
        WD["Independent Watchdog"]
        DE["Decision Engine (DE)"]

        VPPAD["VPP Integration Adapter"]
        FRRAD["FRR Integration Adapter"]

        PORTAL["Integrated Site Management Portal (:8080 proposed)"]

        ISP1 --> VPP
        ISP2 --> VPP
        VPP <-->|Route/FIB sync — TBD| FRR

        HMS -->|Aggregated health observations| DE
        WD -->|Liveness & freshness supervision| HMS

        DE --> VPPAD --> VPP
        DE --> FRRAD --> FRR

        HMS --> PORTAL
        DE --> PORTAL
        WD --> PORTAL
    end

    NMS["Central NMS (Visibility Only — Out of Failover Critical Path)"]
    PORTAL -.-> NMS
    DE -.-> NMS
```

### Core Engineering Principles
1. **Strict Separation of Responsibilities:** HMS gathers and aggregates transport evidence; it never initiates failover. The Decision Engine evaluates policy and verifies actual VPP/FRR forwarding state rather than trusting command acknowledgements.
2. **Fail-Safe Monitoring Semantics:** Missing, delayed, or stale monitoring data is **never** treated as proof that an ISP has failed. A failed external health-check endpoint alone never triggers ISP failover.
3. **VRF-Isolated Health Probing:** ISP 1 probes must never silently egress via ISP 2 (and vice versa). Isolation is enforced and verified at the routing/forwarding layer.
4. **Local Operational Autonomy:** Each site operates independently. A central NMS outage never disrupts local forwarding or automated failover; authorised operators can execute audited manual failover even when HMS is unavailable.
5. **Evidence-Based Delivery:** Every stage distinguishes *Agreed*, *Implemented*, *Tested*, and *Verified* states, documenting known limitations openly.

## Implementation Status (Honest Tracker)

| Stage | Milestone | Status | Evidence / Reference |
| --- | --- | --- | --- |
| **Stage 1** | Lab environment assessment, platform selection & repo baseline | **In Progress** | [Lab Host Baseline](docs/environment/lab-host-baseline.md), [ADR-004](docs/decisions/ADR-004-stage1-lab-platform-wsl2-netns.md) |
| **Stage 1C** | VPP & FRR startup + FRR-to-VPP FIB sync validation on WSL2 | **Next** | Pending |
| **Stage 2** | Single-site dual-WAN simulated topology (`ip netns` + `veth`) | Not Started | — |
| **Stage 3** | VPP + FRR forwarding & route synchronisation verified | Not Started | — |
| **Stage 4** | Controlled & verified manual failover (without HMS) | Not Started | — |
| **Stage 5** | Health Monitoring Service (VRF-isolated ICMP + Cloudflare Workers HTTPS) | Not Started | — |
| **Stage 6** | Decision Engine (automated >50%/60s failover + 300s hold-down failback) | Not Started | — |
| **Stage 7** | Independent Watchdog, process supervision, warm-up state & diagnostics | Not Started | — |
| **Stage 8** | Integrated site-scoped management portal | Not Started | — |
| **Stage 9** | Central NMS (multi-site visibility, out of failover path) | Not Started | — |
| **Stage 10** | Multi-site expansion (HQ + 3 Branches, encrypted overlay, segmentation) | Not Started | — |

## Technology Decisions: Agreed vs. Open

| Area | Current Status | Notes |
| --- | --- | --- |
| Data plane / forwarding | **Agreed:** FD.io VPP | Startup & non-DPDK mode to be validated in Stage 1C |
| Routing daemon | **Agreed:** FRRouting (FRR) | BGP is current protocol candidate |
| FRR-to-VPP FIB integration | **Open** | `linux-cp` + `linux-nl` is leading candidate; must be validated |
| Health monitoring & failover | **Agreed:** Independent HMS, DE, and Watchdog | Schemas and state matrix still under design |
| ISP probe isolation | **Agreed:** Separate per-ISP VRFs | Path isolation must be verified experimentally |
| Controlled HTTPS probe target | **Agreed:** Cloudflare Workers (free tier) | Complements public ICMP checks (`1.1.1.1`, `8.8.8.8`, `9.9.9.9`) |
| Inter-service communication | **Agreed:** Hybrid (sync API + async events) | REST vs. gRPC and MQTT vs. ZeroMQ **not yet selected** |
| Lab platform (MVP Stages 1–8) | **Agreed:** WSL2 Ubuntu 22.04 + `ip netns` | Hyper-V Ubuntu VM on `E:` is approved fallback |
| Inter-site overlay encryption | **Open** | WireGuard / IPsec to be evaluated before Stage 10 |

## Documentation Index

- **Host & Lab Baseline:** [`docs/environment/lab-host-baseline.md`](docs/environment/lab-host-baseline.md)
- **Architecture Decision Records (ADRs):** [`docs/decisions/README.md`](docs/decisions/README.md)
