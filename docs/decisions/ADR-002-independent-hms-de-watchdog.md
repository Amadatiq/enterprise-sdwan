# ADR-002: Separation of Health Monitoring, Decision Engine, and Independent Watchdog

- **Status:** Agreed (Architecture approved; data contracts and messaging stack open)
- **Date:** 2026-11-30 (recorded in repository baseline 2026-12-04)

## Context

Combining WAN probing, failover policy evaluation, actuation, and web UI into one monolithic process creates tight coupling, makes failure modes ambiguous (e.g. mistaking a monitoring crash for an ISP outage), and blocks safe manual failover when monitoring fails.

## Decision

1. **Health Monitoring Service (HMS):** Independently executes per-ISP probes, retains raw probe measurements for diagnostics, compiles aggregated per-ISP health observations, and reports its own service health and observation freshness. **HMS never initiates failover or modifies VPP/FRR.**
2. **Decision Engine (DE):** Independently consumes aggregated observations from HMS (and may query HMS for raw diagnostics when needed), validates freshness, applies failover/recovery policy, coordinates actuation through VPP/FRR adapters, and verifies actual network state. **An HMS observation is evidence, not a command.**
3. **Independent Watchdog:** Runs separately from HMS to detect both process termination and hung/stale application states (alive process not producing fresh observations), triggering bounded restarts via the process supervisor and enforcing a recovery/warm-up state after restart. The watchdog itself must be supervised and observable.
4. **Hybrid communication model:** Synchronous APIs for operational commands/queries; asynchronous messaging for state observations and events.
5. **Fail-safe monitoring semantics:** Missing or stale telemetry must **never** be interpreted as proof of ISP failure.
6. **Site-scoped manual failover:** Authorised local administrators can trigger audited, verified manual failover via the Decision Engine even when HMS is unavailable.

## Known Limitation

Watchdog-managed restarts reduce monitoring downtime but do **not** provide redundant monitoring. If the active ISP fails while HMS is down, automatic failover may not occur (mitigated by audited manual failover and documented transparently).

## Open Items

- Exact HMS individual measurement and aggregated observation schemas.
- API technology (REST vs. gRPC) and messaging technology (MQTT vs. ZeroMQ vs. alternatives).
- Exact warm-up/freshness timeouts, restart backoff limits, and log retention policy.
