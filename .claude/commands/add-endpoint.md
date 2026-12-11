---
description: Add an API endpoint with its rules, tests, audit entry and docs
argument-hint: <METHOD /api/v1/path> <short purpose>
---

Add this endpoint: $ARGUMENTS

Follow these steps in order. Stop and ask if a step touches an item in docs/OPEN_DECISIONS.md.

1. **Find it in the contract.** Look it up in `docs/openapi.yaml`. If it is `x-status: proposed`, note any shape change you need for the PR description. If it is missing, add it there first with `x-status: proposed`.
2. **Find the rules.** List every CR-xx rule in `docs/COMPLIANCE_RULES.md` and, for a transition, the Txx row in `docs/STATE_MACHINE.md` that applies. Write them at the top of your plan.
3. **Write failing tests first** in `api/tests/` (compliance tests in `api/tests/compliance/`), named `test_cr_xxx_...`:
   - happy path, including the audit row it writes
   - each guard, asserting HTTP 422, the exact `code` and `cfr_citation`, and that nothing changed
   - wrong role, and unassigned staff (expect 404 via RLS, not 403)
   - cross-district access
   - for timed rules: before and after the window, using the injected clock
   - for family endpoints: guardian with and without `has_ferpa_rights`
4. **Implement:**
   - Pydantic v2 strict request and response schemas in `app/schemas/`. Response schemas allow-list fields.
   - Router in `app/routers/`, role check as a FastAPI dependency.
   - Business logic in `app/services/`. State changes only through the state machine service.
   - Raise `ComplianceViolationException` for rule failures. No bare 400s.
   - Write the `case_audit_logs` row in the same transaction (`action` as a dotted verb, `metadata` with IDs only).
   - If notices go out, send one batch to both parties (CR-N02).
   - If the rule must also hold in the DB, add or update the trigger or constraint in an Alembic migration and add a test that a raw UPDATE is rejected.
5. **Check:** `uv run ruff check . && uv run mypy --strict app && uv run pytest`. All green.
6. **Update docs in the same change:** change `x-status: proposed` to `implemented` (leave `spec` as is) in `docs/openapi.yaml`; update DATA_MODEL.md / STATE_MACHINE.md / COMPLIANCE_RULES.md test names if they changed; tick the item in `docs/PLAN.md`.
7. **Summarize** for the PR: endpoint, rules enforced, tests added, any change from the proposed shape, any open decision you hit.

Never log or put real names, narratives or other PII in tests, fixtures or logs. Use Bellhaven synthetic data.
