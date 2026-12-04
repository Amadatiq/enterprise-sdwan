# Stage 1 — Lab Environment Baseline

- **Assessment Date:** 2026-12-04
- **Status:** Measured (read-only host inspection completed; VPP/FRR compatibility test pending in Stage 1C)

## 1. Measured Host Hardware & Operating System

| Component | Measured Value |
| --- | --- |
| **Host OS** | Microsoft Windows 11 Pro (Version 10.0.22621, Build 22621, 64-bit) |
| **CPU** | Intel Core i5-8350U @ 1.70 GHz (4 physical cores / 8 logical processors) |
| **CPU ISA / Virt Flags (in WSL2)** | `avx2`, `sse4_2`, `vmx` (VT-x exposed; `/dev/kvm` present) |
| **Total Host RAM** | 15.85 GB (WSL2 default cap: 7.7 GiB RAM + 2.0 GiB swap) |
| **Host Storage** | `C:` 132.4 GB total (~9.9–17 GB free; WSL2 `ext4.vhdx` = 6.62 GB)<br>`E:` 104.4 GB total (~27.2–28 GB free) |
| **Host Hypervisor** | Microsoft Hyper-V (`vmms` Running, Automatic) |

## 2. Verified WSL2 Linux Environment

| Property | Measured Value |
| --- | --- |
| **Distribution** | Ubuntu 22.04.5 LTS (`jammy`) |
| **Kernel** | `6.18.58.1-microsoft-standard-WSL2` x86_64 |
| **Init / Supervisor** | `systemd` (PID 1, `systemctl is-system-running` = `running`) |
| **Built-in Kernel Features (`=y`)** | `CONFIG_NET_NS`, `CONFIG_VETH`, `CONFIG_NF_TABLES`, `CONFIG_HUGETLBFS` (2048 kB pages) |
| **Verified Loadable Kernel Modules (`.ko`)** | `vrf.ko`, `sch_netem.ko`, `tun.ko`, `bridge.ko`, `wireguard.ko`, `xfrm_user.ko` |
| **Pre-installed Toolchain** | `ip` (iproute2), `tc`, Python 3.10.12, Go 1.18.1, Node v22.22.1, Git 2.34.1 |

## 3. Resource Constraints & Safeguards

1. **Tight `C:` Disk Budget:** Because WSL2's `ext4.vhdx` resides on `C:` (~10–17 GB free), the single-site MVP avoids Docker/Containerlab image bloat and uses lightweight native packages + `ip netns` namespaces. Disk usage must be checked before and after installing VPP and FRR.
2. **Tight 16 GB Host RAM:** Multi-VM topologies are avoided during Stages 1–8. A bounded `.wslconfig` memory limit (e.g., 5–6 GB) should be applied if host memory pressure increases.
3. **Native Linux Filesystem:** The repository and all runtime configs/sockets live under `~/enterprise-sdwan` on `ext4` (never under `/mnt/c/`) to preserve Linux permissions, Unix domain socket support (`vppctl`, `vtysh`), and I/O performance.

## 4. Stage 1C Validation Gate (Required Before Stage 2)

Before building the Stage 2 dual-WAN topology, the following must be tested and recorded on this WSL2 environment:
- [ ] Verify FD.io VPP package installation on Ubuntu 22.04 (`jammy`) and disk footprint.
- [ ] Verify VPP starts cleanly with DPDK disabled (using `memfd` / hugepages and virtual interfaces).
- [ ] Verify FRRouting (`frr`) installs and starts cleanly under `systemd`.
- [ ] Evaluate and validate FRR-to-VPP route/FIB synchronisation (`linux-cp` + `linux-nl` candidate).
- [ ] Verify `ip link add ... type vrf` (`vrf.ko`) and `tc qdisc ... netem loss 60%` (`sch_netem.ko`) load and operate cleanly.

If VPP hits a blocking WSL2 kernel incompatibility, fall back to the approved **Option B: dedicated Hyper-V Ubuntu VM stored on `E:`** (see [ADR-004](../decisions/ADR-004-stage1-lab-platform-wsl2-netns.md)).
