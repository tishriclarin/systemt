# SystemT engineering plan

## Approved product architecture — 2026-12-11

SystemT is the larger version of RadiusT, encompassing its RADIUS management capabilities and extending them into comprehensive ISP ERP, billing, accounting and operations. RadiusT is a dedicated direct handler of RadiusCore. SystemT also connects directly to RadiusCore; a running RadiusT instance is not a prerequisite. RadiusCore remains an independent AAA engine.

```mermaid
flowchart TD
  RT[RadiusT] <--> RC[RadiusCore]
  ST[SystemT] <--> RC
  RC <--> NET[Network infrastructure]
```

## Integration requirements

- Use shared Rust-first management libraries, versioned contracts and reusable data models rather than duplicating RadiusT functionality.
- Support authenticated and authorized direct connections; local Unix-domain sockets and external HTTPS/TLS where supported by the agreed management contract.
- Preserve RadiusCore ownership of AAA execution. Management application outages must not interrupt AAA processing.
- Support concurrent authorized management clients with version checks, idempotency, audit logs, conflict detection and safe rollback. Do not assume direct database writes are a supported control interface.
- SystemT owns ERP workflows; define ownership boundaries for subscriber, billing and AAA data, and reconcile changes reliably.

## Work breakdown

| ID | Task | Dependencies | Status |
|---|---|---|---|
| ST-RC-001 | Inventory RadiusCore management interfaces and RadiusT reusable components | None | Pending |
| ST-RC-002 | Define versioned shared management contract and ownership boundaries | ST-RC-001 | Pending |
| ST-RC-003 | Implement shared authenticated Rust-first client | ST-RC-002 | Pending |
| ST-RC-004 | Integrate direct RadiusCore management into SystemT | ST-RC-003 | Pending |
| ST-RC-005 | Integrate subscriber provisioning and ERP reconciliation | ST-RC-004 | Pending |
| ST-RC-006 | Test independence, concurrent changes, replay, failures and recovery | ST-RC-004, ST-RC-005 | Pending |
| ST-RC-007 | Validate deployment and document release evidence | ST-RC-006 | Pending |

Acceptance: SystemT manages RadiusCore without RadiusT installed or running; RadiusT independently manages RadiusCore; simultaneous authorized management is consistent; AAA continues during management outages; failed or replayed operations do not corrupt state. Record reproducible test evidence before claiming completion.

This is an initial architecture workstream, not the complete SystemT engineering plan. Reconcile with canonical VSS-IT engineering standards and existing project blueprints before implementation.
