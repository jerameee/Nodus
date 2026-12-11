# Build plan

Solo build, about 14 build hours a week (17.5 total). Phases run in sequence; each ends at a gate with a test. Source: the re-sequenced MVP plan of Dec 11, 2026 (Claude Doc, "Nodus MVP plan, re-sequenced for a solo build"), which also holds the capacity math, outside dependencies and risks.

**How Claude Code uses this file:** pick the first unchecked item in the current phase, do it in one small PR, tick it in the same PR. Don't start a later phase's items early unless Jeremy asks. Re-estimate after Phase 1.

| Phase | Dates | Build hrs | Gate |
|---|---|---|---|
| 0. Foundations | Dec 14, 2026 – Jan 29, 2027 | 70 | Transition table and notice list sent to counsel; skeleton deploys through CI |
| 1. Compliance core | Feb 1 – May 14, 2027 | 185 | Compliance suite passes every timer, role and transition rule |
| 2. Coordinator workflows | May 17 – Aug 13, 2027 | 155 | Demo-ready on synthetic data |
| 3. Investigation and adjudication | Aug 16 – Nov 12, 2027 | 170 | One synthetic case runs intake → appeal → archive |
| 4. Family portal | Nov 15, 2027 – Jan 21, 2028 | 90 | Guardian sees evidence only in windows, loses access on FERPA revoke |
| 5. Hardening and trust | Jan 24 – Apr 28, 2028 | 175 | Trust packet, restore drill, accessibility pass |
| 6. Pen test and fixes | May 1 – May 26, 2028 | 25 | No open critical or high findings |
| 7. Pilot onboarding | May 29 – Jun 16, 2028 | 40 | Build-ready; go-live with the 2028–29 school year |

## Phase 0. Foundations
- [x] CLAUDE.md and docs set (this PR)
- [ ] Jeremy reviews proposed endpoints, tables and transitions; answers or defers OD-1 to OD-4
- [ ] Scaffold `api/` (uv, FastAPI app factory, settings, health endpoint, ruff, mypy --strict, pytest)
- [ ] Scaffold `web/` (Next.js 15, TS strict, lint, typecheck, test, chosen component library)
- [ ] Local dev: Docker Compose with Postgres 16 and Azurite (Blob emulator)
- [ ] GitHub Actions CI: ruff, mypy, pytest, web lint/typecheck/test, path filters
- [ ] Choose Bicep or Terraform (ADR); dev environment as code: resource group, Container Apps env, Postgres, Storage, Key Vault, private endpoints
- [ ] Skeleton API and web deploy to dev through CI
- [ ] Transition table export from STATE_MACHINE.md + COMPLIANCE_RULES.md for counsel (send by Jan 29, 2027)
- [ ] Notice template list (one per `notice_type`) for counsel
- [ ] Synthetic data generator for Bellhaven Unified School District

## Phase 1. Compliance core
- [ ] SQLAlchemy models and first Alembic migration for DATA_MODEL.md (spec + accepted proposed tables)
- [ ] RLS policies and `SET LOCAL` session dependency; cross-tenant and unassigned-staff tests (CR-S01, CR-S02)
- [ ] `case_audit_logs` grants, append-only trigger, audit helper used by every write (CR-A01, CR-A02)
- [ ] ComplianceViolation exception and 422 handler (CR-E01, CR-E02)
- [ ] Injectable clock
- [ ] State machine service: T01–T12 with guards, per STATE_MACHINE.md
- [ ] `BEFORE UPDATE` trigger mirroring transitions, timers, role exclusion, archive lock
- [ ] Role assignment API with four-way exclusion (CR-R01–R04, R06)
- [ ] Timer sweep job (archive after appeal window)
- [ ] Entra ID staff sign-in, sessions (15-min idle, 8-hr max), RBAC dependencies
- [ ] Compliance test suite: every CR rule with a test at API and DB level
- [ ] Recheck rule mapping after ATIXA K–12 course (Mar 1, 2027)

## Phase 2. Coordinator workflows
- [ ] Workspace 1: screen 1.1 intake with receipt; screen 1.2 action tickets
- [ ] Workspace 2: 2.1 triage queue, 2.2 supportive measures, 2.3 role assigner, 2.4 compliance clock and audit view
- [ ] Manual person and guardian entry
- [ ] OneRoster CSV import with >5% circuit breaker, identity resolution, conflicts list, legal hold
- [ ] Demo script on synthetic data

## Phase 3. Investigation and adjudication
- [ ] Evidence upload to WORM Blob, classification, vault lock
- [ ] Watermarked PDFs and 15-min user delegation SAS links
- [ ] Workspace 3: 3.1 dossier, 3.2 evidence tagger, 3.3 release and party response review
- [ ] Workspace 4: 4.1 clean-slate reader, 4.2 Q&A screening, 4.3 determination builder
- [ ] Workspace 5: 5.1 appeal packet, 5.2 appeal decision and archive lock
- [ ] Notice generation and email dispatch (simultaneous batches, WORM PDF copies)
- [ ] End-to-end synthetic case test: intake to archive

## Phase 4. Family portal
- [ ] Entra External ID magic link + MFA
- [ ] `has_ferpa_rights` check on every request
- [ ] Workspace 6: 6.1 status and countdown, 6.2 supportive measures inbox, 6.3 time-gated viewer with responses, 6.4 written Q&A

## Phase 5. Hardening and trust
- [ ] Production environment, monitoring and alerts
- [ ] Backup restore drill
- [ ] Incident response and 24-hour breach runbooks
- [ ] Accessibility pass and conformance report
- [ ] SOC 2 readiness: policies, control map, evidence
- [ ] SDPC NDPA and trust packet
- [ ] End-to-end tests for both portals

## Phase 6. Pen test and fixes
- [ ] Independent web app and API pen test of both portals; fix; retest letter

## Phase 7. Pilot onboarding
- [ ] District tenant setup, roster import, training, UAT

## Deferred until after the first pilot
Live OneRoster REST sync and no-contact watchdog; Clever and ClassLink SSO; one-click clone to general conduct; external investigators as a separate user type (Entra B2B guests for now); SOC 2 Type I exam (fall 2028).
