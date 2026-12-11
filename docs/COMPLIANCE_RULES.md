# Compliance rules

Each rule maps a legal requirement to the code that enforces it and the test that proves it. Rule IDs are stable: cite them in code comments (`# CR-T01`) and test names (`test_cr_t01_...`). When a rule changes, keep its ID and record the change in the history at the bottom.

**Regulatory baseline:** 34 CFR Part 106 as amended by the 2020 Title IX Rule (restored, and per the PRD recodified Sept 2026), FERPA (34 CFR Part 99), COPPA, PPRA, SDPC NDPA v2.1. Section citations below use the 2020 rule's paragraph numbers, which is also what the TECH_SPEC uses.

> **Counsel review needed.** This table is the Phase 0 deliverable that goes to K–12 Title IX counsel (PLAN.md, Phase 0 exit gate). The citations, and whether the Sept 2026 recodification changed any paragraph numbers, have not yet been checked by counsel. Nothing here is legal advice.

**Enforcement layers:** **API** = state machine service / FastAPI dependency. **DB** = PostgreSQL trigger, constraint, RLS or grant. **Infra** = Azure configuration. **Proc** = process or template, not code.

## Timers and transitions (T)

| ID | Rule | Citation | Enforced in | Test (planned) |
|---|---|---|---|---|
| CR-T01 | Report cannot be released until the evidence inspection window has ended | § 106.45(b)(5)(vi) | API T05, DB trigger | `test_cr_t01_release_report_blocked_during_evidence_window` |
| CR-T02 | Evidence inspection window is at least 10 days from release | § 106.45(b)(5)(vi) | API T04/T07 sets `now + 10d`; DB check `evidence_window_ends_at >= released_at + 10d` | `test_cr_t02_evidence_window_is_10_days` |
| CR-T03 | Written Q&A and determination cannot start until the report review window has ended | § 106.45(b)(5)(vii) | API T06, DB trigger | `test_cr_t03_open_qa_blocked_during_report_window` |
| CR-T04 | Report review window is at least 10 days | § 106.45(b)(5)(vii) | API T05; DB check | `test_cr_t04_report_window_is_10_days` |
| CR-T05 | Delays and extensions only for good cause, with written notice to both parties stating the reason | § 106.45(b)(1)(v) | API T12; `timer_extensions` row; notices | `test_cr_t05_extension_requires_reason_and_notifies_both` |
| CR-T06 | Timers can be lengthened, never shortened | § 106.45(b)(5)(vi)–(vii) | API T12; DB trigger rejects an earlier `*_window_ends_at` | `test_cr_t06_cannot_shorten_window` |
| CR-T07 | Evidence must be fully classified before release; evidence is locked during inspection | § 106.45(b)(5)(vi) | API T04/T07; `evidence_locked` | `test_cr_t07_unclassified_evidence_blocks_release` |
| CR-T08 | New evidence after inspection re-opens inspection for both parties before determination | § 106.45(b)(5)(vi) (equal opportunity) | API T07 (proposed) | `test_cr_t08_reopen_evidence_new_window` |
| CR-T09 | Only defined transitions; any other state change is rejected | § 106.45(b)(1) (published grievance process) | API; DB trigger whitelist of (from, to) pairs | `test_cr_t09_undefined_transition_rejected` |
| CR-T10 | Determination is final only when the appeal window passes with no appeal, or on appeal decision | § 106.45(b)(7)(iii) | API T10/T11 | `test_cr_t10_archive_blocked_while_appeal_window_open` |
| CR-T11 | Appeal accepted only before `appeal_window_ends_at` and on a listed ground | § 106.45(b)(8)(i) | API T09 (proposed) | `test_cr_t11_late_appeal_rejected` |

## Roles and impartiality (R)

| ID | Rule | Citation | Enforced in | Test (planned) |
|---|---|---|---|---|
| CR-R01 | Decision-maker is not the coordinator or the investigator | § 106.45(b)(7)(i) | API `PUT /roles`, DB trigger | `test_cr_r01_dm_cannot_be_coordinator_or_investigator` |
| CR-R02 | Appeal officer is not the decision-maker, investigator or coordinator | § 106.45(b)(8)(iii)(A) | API, DB trigger | `test_cr_r02_appeal_officer_distinct` |
| CR-R03 | Coordinator is not the investigator. **Spec rule, stricter than the 2020 rule.** See OD-4 | TECH_SPEC 2.3 | API, DB trigger | `test_cr_r03_coordinator_not_investigator` |
| CR-R04 | A person who is a party, witness or advisor on a case holds no grievance role on it | § 106.45(b)(1)(iii) (conflict of interest) | API, DB trigger | `test_cr_r04_participant_cannot_hold_role` |
| CR-R05 | Only the assigned decision-maker screens questions and issues the determination; only the assigned appeal officer decides the appeal | § 106.45(b)(6)(ii), (b)(7), (b)(8) | API dependency | `test_cr_r05_only_assigned_dm_issues_determination` |
| CR-R06 | Role changes after investigation starts are audit-logged with a reason and re-checked for conflicts | § 106.45(b)(1)(iii) | API, audit | `test_cr_r06_role_change_logged` |
| CR-R07 | Decision-maker's clean-slate view excludes intake narrative, triage notes and supportive-measure history (prototype reading, confirm) | § 106.45(b)(1)(ii), (iv) | API response schema | `test_cr_r07_clean_slate_view_fields` |

## Written Q&A, determination and appeal (Q)

| ID | Rule | Citation | Enforced in | Test (planned) |
|---|---|---|---|---|
| CR-Q01 | Each party may submit written, relevant questions to parties and witnesses, and limited follow-up questions | § 106.45(b)(6)(ii) | API (proposed `POST /written-qa`) | `test_cr_q01_party_can_submit_question` |
| CR-Q02 | Excluding a question requires a written rationale given to the asking party | § 106.45(b)(6)(ii) | API `PATCH /screen`; DB `CHECK (relevance_status <> 'excluded' OR length(exclusion_rationale) > 0)` | `test_cr_q02_exclusion_requires_rationale` |
| CR-Q03 | Questions about a complainant's prior sexual behavior are flagged as presumptively not relevant, except the two exceptions | § 106.45(b)(6)(ii) | UI warning + screening checklist (Proc) | `test_cr_q03_rape_shield_flag_shown` |
| CR-Q04 | Determination cannot issue while any question is pending review | § 106.45(b)(6)(ii) | API T08 | `test_cr_q04_pending_qa_blocks_determination` |
| CR-Q05 | Written determination contains every required section | § 106.45(b)(7)(ii) | API T08 schema | `test_cr_q05_determination_sections_required` |
| CR-Q06 | Standard of evidence applied is the district's configured standard and is stated in the determination | § 106.45(b)(1)(vii) | Config (OD-3), API T08 | `test_cr_q06_standard_stated` |
| CR-Q07 | Appeal grounds limited to: procedural irregularity affecting outcome, new evidence not reasonably available, conflict of interest or bias | § 106.45(b)(8)(i) | API T09 enum | `test_cr_q07_appeal_ground_enum` |
| CR-Q08 | On appeal, the other party is notified and both get an equal chance to submit a written statement | § 106.45(b)(8)(iii) | API T09/T11 | `test_cr_q08_appeal_notifies_other_party` |

## Intake, supportive measures and dismissal (I)

| ID | Rule | Citation | Enforced in | Test (planned) |
|---|---|---|---|---|
| CR-I01 | `actual_knowledge_at` is set by the server in UTC on submit and never edited | § 106.30, § 106.44(a) | API; DB trigger blocks UPDATE of the column | `test_cr_i01_actual_knowledge_immutable` |
| CR-I02 | Incident narrative is locked on submit; corrections are appended, not overwritten | § 106.45(b)(10) | API; DB trigger | `test_cr_i02_narrative_locked` |
| CR-I03 | Coordinator outreach to the complainant about supportive measures is logged, with the offer of a formal complaint | § 106.44(a) | API, `supportive_measures`, audit | `test_cr_i03_outreach_logged` |
| CR-I04 | A declined supportive measure records who declined and why | § 106.45(b)(10)(ii) | DB `CHECK (status <> 'declined_by_party' OR declined_reason IS NOT NULL)` | `test_cr_i04_decline_requires_reason` |
| CR-I05 | A case requires a signed formal complaint (complainant, guardian or coordinator) | § 106.30, § 106.6(g) | API T01 | `test_cr_i05_escalate_requires_signed_complaint` |
| CR-I06 | Mandatory dismissal when conduct is not sexual harassment as defined, not in the education program or activity, or not in the U.S.; permissive dismissal on withdrawal, respondent no longer enrolled/employed, or unable to gather evidence | § 106.45(b)(3)(i)–(ii) | API T03 reason enum | `test_cr_i06_dismissal_reason_enum` |
| CR-I07 | Dismissal notice with reasons goes to both parties simultaneously | § 106.45(b)(3)(iii) | API T03 | `test_cr_i07_dismissal_notice_simultaneous` |
| CR-I08 | Staff action tickets contain no Title IX label, allegation or narrative | PRD 2.4 (privacy, § 106.71 confidentiality) | API ticket serializer allow-list | `test_cr_i08_ticket_has_no_title_ix_fields` |
| CR-I09 | Withdrawal of a party from the SIS alerts the coordinator for dismissal review, never deletes | § 106.45(b)(3)(ii), (b)(10) | CSV import job | `test_cr_i09_withdrawal_alerts_and_keeps` |

## Notices (N)

| ID | Rule | Citation | Enforced in | Test (planned) |
|---|---|---|---|---|
| CR-N01 | Written notice of allegations to all known parties, with time to prepare before any initial interview | § 106.45(b)(2) | API T02 (proposed) | `test_cr_n01_notice_of_allegations_sent` |
| CR-N02 | Determinations, dismissals, delays and appeal decisions are sent to both parties at the same time (one transaction, one batch) | § 106.45(b)(1)(v), (b)(3)(iii), (b)(7)(iii), (b)(8)(iii) | API notice dispatcher | `test_cr_n02_notices_simultaneous` |
| CR-N03 | Notices go to a guardian only while `has_ferpa_rights = true` | FERPA § 99.4; § 106.6(g) | API notice dispatcher | `test_cr_n03_revoked_guardian_gets_no_notice` |
| CR-N04 | Every notice is stored as a WORM PDF with delivery receipt | § 106.45(b)(10) | `case_notices`, Blob | `test_cr_n04_notice_archived` |
| CR-N05 | Party is notified of the date, time, participants and purpose of any interview or meeting, with time to prepare | § 106.45(b)(5)(v) | Proc / template (MVP) | n/a |

## Audit, retention and records (A, D)

| ID | Rule | Citation | Enforced in | Test (planned) |
|---|---|---|---|---|
| CR-A01 | Every case action writes an audit row in the same transaction | § 106.45(b)(10) | API; DB | `test_cr_a01_transition_writes_audit_row` |
| CR-A02 | `case_audit_logs` is append-only: app role has INSERT and SELECT only, plus a trigger that rejects UPDATE/DELETE | § 106.45(b)(10) | DB grants + trigger | `test_cr_a02_audit_update_rejected` |
| CR-A03 | Every evidence view, SAS link issue and download is logged with actor and time | § 106.45(b)(10); FERPA § 99.32 (record of disclosures) | API | `test_cr_a03_sas_issue_logged` |
| CR-D01 | Case records, evidence, notices and audit kept 7 years from closure (`retention_expires_at = closed_at + 2555 days`) | § 106.45(b)(10) | DB, Blob WORM | `test_cr_d01_retention_date_set_on_close` |
| CR-D02 | `closed_archived` cases cannot be updated or deleted | § 106.45(b)(10) | DB trigger | `test_cr_d02_archived_case_immutable` |
| CR-D03 | A person with case history is never hard-deleted by SIS import (legal hold) | § 106.45(b)(10) | Import job; DB FK `ON DELETE RESTRICT` | `test_cr_d03_legal_hold_blocks_delete` |
| CR-D04 | Evidence blobs live in a container with version-level immutability, 2,555-day retention | § 106.45(b)(10) | Infra | IaC policy check |
| CR-D05 | Training materials for coordinators, investigators, decision-makers and informal resolution facilitators are kept 7 years and posted publicly | § 106.45(b)(10)(i)(D), (b)(10)(i) | Proc (Phase 2 training tracker) | n/a |
| CR-D06 | Contract termination deletion (NDPA 60 days) does not override Title IX retention | NDPA retention carve-out addendum | Proc / contract | n/a |

## Privacy, access and isolation (S, F)

| ID | Rule | Citation | Enforced in | Test (planned) |
|---|---|---|---|---|
| CR-S01 | Staff see only cases in their district where they hold a role | FERPA § 99.31(a)(1) (legitimate educational interest) | DB RLS | `test_cr_s01_unassigned_staff_cannot_read_case` |
| CR-S02 | Cross-district access is impossible, including for coordinators | FERPA; NDPA | DB RLS on `district_id` | `test_cr_s02_cross_tenant_read_blocked` |
| CR-S03 | Parties and guardians get evidence links only during `evidence_inspection_10d` and `report_review_10d`, for 15 minutes, read-only, watermarked with viewer identity | § 106.45(b)(5)(vi)–(vii); PRD | API SAS endpoint; Blob user delegation SAS | `test_cr_s03_sas_denied_outside_window` |
| CR-S04 | Only `directly_related` evidence is shown to parties in inspection; `excluded_privileged` never is | § 106.45(b)(1)(x), (b)(5)(i), (b)(5)(vi) | API query filter | `test_cr_s04_privileged_evidence_hidden` |
| CR-F01 | Guardian access requires `has_ferpa_rights = true`, checked per request | FERPA § 99.4, § 99.10; § 106.6(g) | API dependency + RLS | `test_cr_f01_revoked_guardian_denied` |
| CR-F02 | When a student turns 18, FERPA rights transfer to the student (eligible student). Guardian access needs a review | FERPA § 99.5 | Not yet designed, see OD-10 | n/a |
| CR-F03 | Students under 13: district-authorized consent before any student account | COPPA; PRD 5 | Depends on OD-1 | n/a |
| CR-F04 | No student PII used for advertising, sale or model training | FERPA § 99.31(a)(1)(i)(B); NDPA | Proc, SECURITY.md | n/a |

## Errors (E)

| ID | Rule | Enforced in | Test (planned) |
|---|---|---|---|
| CR-E01 | Every rule violation returns HTTP 422 `{error: "compliance_violation", code, cfr_citation, message, details}` | API exception handler | `test_cr_e01_violation_shape` |
| CR-E02 | A rejected transition changes nothing (no partial writes) and writes a `transition_rejected` audit row in a separate transaction | API | `test_cr_e02_rejected_transition_no_side_effects` |

## History

- 2026-12-11: First draft from PRD v2.0, TECH_SPEC v1.0 and prototype findings. Not yet reviewed by counsel.
