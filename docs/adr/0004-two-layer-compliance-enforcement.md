# 0004. Enforce compliance rules in the service and in the database

- **Status:** Accepted (PRD 2.3, TECH_SPEC 2.2)
- **Date:** 2026-12-11

## Context
A bug, a script or a future endpoint must not be able to move a case early, overlap roles, or edit the audit log.

## Decision
Every rule lives in two places: the state machine service (friendly HTTP 422 with CFR citation) and a PostgreSQL trigger, constraint, grant or RLS policy (last line of defense). The transition table in STATE_MACHINE.md is the single source both are built from.

## Consequences
- Each rule needs a test at both layers (call the API; attempt a raw UPDATE).
- Changing a rule means changing docs, service, trigger migration and tests in one PR.
- Rules are keyed by `ruleset_version` so a later rule change does not need a schema rewrite (ADR 0008).
