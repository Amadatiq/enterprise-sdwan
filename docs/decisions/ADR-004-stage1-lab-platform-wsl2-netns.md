# ADR-004: Stage 1 Lab Platform Selection (WSL2 Ubuntu 22.04 + `ip netns`)

- **Status:** Agreed (Contingent on Stage 1C VPP/FRR validation on WSL2 kernel)
- **Date:** 2026-12-04

## Context

The available development laptop has 4 physical cores (8 threads, `AVX2` + `SSE4.2` + `VT-x`), 15.85 GB RAM, ~10–17 GB free on `C:`, and ~27 GB free on `E:`. Running multiple full virtual machines or pulling large container image sets immediately would exhaust host RAM and `C:` storage during Stage 1–8 single-site MVP development.

Read-only inspection of the pre-existing **WSL2 Ubuntu 22.04.5 LTS** environment (kernel `6.18.58.1-microsoft-standard-WSL2`) confirmed:
- `systemd` active as PID 1,
- Built-in `CONFIG_NET_NS`, `CONFIG_VETH`, `CONFIG_NF_TABLES`, `CONFIG_HUGETLBFS`,
- Loadable kernel modules present for `vrf.ko`, `sch_netem.ko`, `tun.ko`, `bridge.ko`, `wireguard.ko`, and `xfrm_user.ko`.

## Options Considered

1. **Option A — Existing WSL2 Ubuntu 22.04 + `ip netns` + Native VPP & FRR (Selected for Stages 1–8):** Lowest RAM/disk overhead (~1.5–2.5 GB RAM, ~1.5–2 GB disk); simulates LAN, ISP1, ISP2, and upstream targets cleanly with `ip netns` + `veth` + `tc netem`. Requires Stage 1C validation of VPP startup (non-DPDK) and FRR–VPP sync on the WSL2 kernel.
2. **Option B — Dedicated Hyper-V Ubuntu VM on `E:` (Approved Fallback):** Stock Ubuntu kernel parity and `E:` disk isolation (27 GB free), at the cost of a fixed 4–6 GB RAM slice and ~12–15 GB disk.
3. **Option C — Docker / Containerlab (Deferred to Stage 10):** Valuable for 4-site multi-node expansion later, but unnecessary 6–12 GB disk overhead on `C:` during single-site MVP work.

## Decision

Proceed with **Option A (WSL2 Ubuntu 22.04 + `ip netns` + native VPP & FRR)** for the single-site MVP, keeping the repository in native Linux storage (`~/enterprise-sdwan`). If Stage 1C reveals any blocking VPP incompatibility with the Microsoft WSL2 kernel, switch to **Option B (Hyper-V Ubuntu VM on `E:`)**.

## Verification Required

Stage 1C must validate VPP installation, non-DPDK startup, FRR operation, `linux-cp`/`linux-nl` route synchronisation, `vrf.ko`, and `sch_netem.ko` before proceeding to Stage 2.
