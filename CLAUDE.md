# CLAUDE.md

Nodus is a Title IX compliance management portal for U.S. K–12 school districts and charter networks, built by Evoghen LLC. Compliance is enforced by the software: a deterministic case state machine, statutory timers, four-way role separation, an append-only audit log, and 7-year WORM retention. One person (Jeremy) builds it, about 14 build hours a week, with Claude Code.

**Status (Dec 11, 2026):** docs only, no code yet. Phase 0 of [docs/PLAN.md](docs/PLAN.md) scaffolds the repo. Update the Commands and Layout sections below when it does.

## Read first

| When you are… | Read |
|---|---|
| Touching case states, timers, transitions or roles | [docs/STATE_MACHINE.md](docs/STATE_MACHINE.md) and [docs/COMPLIANCE_RULES.md](docs/COMPLIANCE_RULES.md) |
| Adding or changing a table or column | [docs/DATA_MODEL.md](docs/DATA_MODEL.md) |
| Adding or changing an endpoint | [docs/openapi.yaml](docs/openapi.yaml), then `/add-endpoint` |
| Handling PII, auth, secrets, files, logs | [docs/SECURITY.md](docs/SECURITY.md) |
| Unsure what a term means | [docs/GLOSSARY.md](docs/GLOSSARY.md) |
| Picking the next task | [docs/PLAN.md](docs/PLAN.md) |
| Hitting a question the docs don't answer | [docs/OPEN_DECISIONS.md](docs/OPEN_DECISIONS.md) |
| Wondering why a choice was made | [docs/adr/](docs/adr/) |
| Needing the full original requirements | [docs/PRD.md](docs/PRD.md), [docs/TECH_SPEC.md](docs/TECH_SPEC.md) |

## Stack

- **API:** Python 3.12+, FastAPI, Pydantic v2 (strict), SQLAlchemy 2.0 async (asyncpg), Alembic. `mypy --strict`, `ruff`, `pytest`.
- **DB:** PostgreSQL 16 (Azure Flexible Server) with row-level security and `BEFORE UPDATE` compliance triggers.
- **Web:** Next.js 15, TypeScript strict. Portal A (district staff, workspaces 1–5) and Portal B (family hub, workspace 6).
- **Identity:** Microsoft Entra ID for staff (pilot: Entra only). Entra External ID magic link + MFA for parents and guardians.
- **Azure, US regions only** (East US 2 / West US 2): Container Apps (API + scheduled jobs), Blob Storage with version-level WORM, Key Vault CMK, private endpoints.
- **Pilot simplifications** (see [docs/adr/](docs/adr/)): Container Apps jobs instead of Celery/Redis; manual roster entry plus OneRoster CSV import instead of live REST sync.

## Commands (planned, confirm after scaffolding)

```bash
# API (api/)
uv sync                      # install
uv run ruff check . && uv run ruff format --check .
uv run mypy --strict app
uv run pytest                # full suite; compliance tests live in tests/compliance/
uv run alembic upgrade head
uv run fastapi dev app/main.py

# Web (web/)
pnpm install && pnpm lint && pnpm typecheck && pnpm test && pnpm dev
```

CI runs ruff, mypy --strict and pytest on every PR. Don't merge red.

## Layout (planned)

```
api/        FastAPI app: app/{models,schemas,services,routers,jobs}, alembic/, tests/
web/        Next.js app, route groups (staff) and (family)
infra/      Bicep or Terraform for Azure
docs/       Everything linked above
.claude/    Slash commands
```

## Compliance rules that must never break

These are the product. A change that weakens one is a bug even if tests pass. Each has an ID in [docs/COMPLIANCE_RULES.md](docs/COMPLIANCE_RULES.md); cite it in code comments and test names (for example `test_cr_t01_release_report_blocked_during_evidence_window`).

1. **State changes go through the state machine service only.** Never assign `current_state` anywhere else. Every transition is an explicit endpoint under `/cases/{id}/transitions/`. The DB trigger re-checks the same rules, so both layers must agree.
2. **Timers.** Evidence inspection and report review are each at least 10 days. No transition out of a timed window before `*_window_ends_at`. Extensions only via `extend-timer` with a good-cause reason, an audit entry and simultaneous notices to both parties.
3. **Role separation.** Coordinator, investigator, decision-maker and appeal officer are four different people on a case (spec rule; see OD-4 before relaxing it). Enforce in the API and the trigger.
4. **Audit log is append-only.** Every state change, role change, evidence action, notice, timer extension, access to evidence and screening decision writes a `case_audit_logs` row in the same transaction. No UPDATE or DELETE on that table, ever, including in migrations.
5. **Retention and legal hold.** Nothing tied to a case is hard-deleted for 7 years after closure (2,555 days). `closed_archived` cases are read-only. SIS removals deactivate, never delete, a person with case history.
6. **Tenant and case isolation.** Every request sets `app.current_district_id` and `app.current_person_id` with `SET LOCAL`. RLS is on for every table holding case or person data. Never use a role that bypasses RLS in request paths.
7. **FERPA gate.** A guardian sees a case only while `person_relationships.has_ferpa_rights = true`, checked on every request. Revocation cuts access and future notices at once.
8. **Evidence access.** Parties and guardians get read-only 15-minute SAS links, watermarked, only in `evidence_inspection_10d` or `report_review_10d`.
9. **Compliance errors are HTTP 422** with `{error, code, cfr_citation, message, details}`. Never a 400/500 for a rule violation, never a silent no-op.
10. **Simultaneous notices.** Determinations, dismissals, delays and appeal outcomes go to both parties at the same time.
11. **Staff action tickets carry no Title IX labels or narrative.**

## Working rules

- **Don't decide open decisions.** If work touches an item in [docs/OPEN_DECISIONS.md](docs/OPEN_DECISIONS.md), build it configurable or stop and ask. Don't pick a value and move on.
- **Proposed ≠ approved.** Endpoints and tables marked `proposed` in the docs are drafts. Implementing one is fine; when you do, flag any change to its shape in the PR description.
- **Synthetic data only.** Never put real student, parent or staff data in code, fixtures, seeds, logs, prompts or screenshots. Use the fictional Bellhaven Unified School District.
- **No PII in application logs.** Log IDs, not names, narratives or emails.
- **Secrets** come from Key Vault via managed identity. Only `.env.example` is committed.
- **Tests first for compliance logic.** Every rule in COMPLIANCE_RULES.md has at least one test that proves the violation is rejected. A new transition needs happy-path, timer, role and wrong-state tests.
- **Time** is timezone-aware UTC in storage and logic (`datetime.now(timezone.utc)`), shown in the district's timezone. Inject a clock so tests can move time; never `sleep`.
- **Migrations** are Alembic only, reversible where possible, and never drop or rewrite case, evidence, notice or audit data.
- **Accessibility:** WCAG 2.1 AA for every screen. Use the chosen component library, label every input, keyboard-test.
- **Small PRs** on a branch, one plan item each. Update the docs in the same PR when behavior changes.

## Product positioning (applies to copy, docs, seed data and UI text)

- Evoghen is a technical consultant plus a portal. The product supports a district's own Title IX staff; it does not investigate or adjudicate, and no text should offer investigation or adjudication services.
- Never claim ATIXA certification for Evoghen, Jeremy or the product.
- Never name the U.S. Department of Education as a client or partner.
- The software does not give legal advice. Notice templates are reviewed by the district's counsel.
