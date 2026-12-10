# SystemT engineering plan

Status: repository initialized; documentation only. No implementation, deployment, or release is asserted.

| Task | Dependency | Acceptance criterion | Status |
| --- | --- | --- | --- |
| SYS-001 | None | Register the ERP scope and component map. SystemT owns official ERP records; North Office is a separate authorized operator. | In review |
| SYS-002 | SYS-001 | Inventory existing components without copying private source or database material. Review ownership and interfaces. | Planned |
| SYS-003 | SYS-002 | Validate a synthetic journal and period-close workflow, with approvals, balanced postings, and a reproducible audit receipt. | Planned |

Follow the VSS-IT engineering plan: Rust-first, not Rust-only; security by design; approved runtime declarations; human review before main or production. Update both plans with each change and distinguish planned work from verified results. Keep credentials, client material and private source out of the public repository.
