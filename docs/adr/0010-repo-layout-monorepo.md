# 0010. One repository: api/, web/, infra/, docs/

- **Status:** Proposed (OD-19)
- **Date:** 2026-12-11

## Context
One developer, one Claude Code session, shared docs.

## Decision
Monorepo with `api/` (FastAPI), `web/` (one Next.js app with `(staff)` and `(family)` route groups), `infra/` (Bicep or Terraform, chosen in Phase 0) and `docs/`.

## Consequences
- One CI workflow with path filters.
- If the pen test or security review prefers isolating Portal B, split `web/` into two apps; route groups keep that cheap.
