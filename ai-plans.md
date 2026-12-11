# SystemT AI execution plan

Updated 2026-12-11. Governing tasks: `plans.md`, ST-RC-001 through ST-RC-007.

1. Load canonical engineering standards and project bootstrap; report missing sources as blockers.
2. Inspect RadiusCore and RadiusT repositories and contracts before implementing ST-RC-001/002. Do not assume interfaces already exist.
3. Execute ST-RC-003 through ST-RC-005 in dependency order; reuse shared code and maintain direct SystemT-to-RadiusCore operation without RadiusT.
4. Execute ST-RC-006/007 using isolated test environments; record actual results, failures, security checks and deployment evidence.
5. Keep both planning files synchronized, preserve stable task IDs, use branches and pull requests, and report blockers immediately. Never mark untested features complete.

Current state: architecture documented; implementation and testing pending.
