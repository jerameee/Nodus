# Case state machine

Every Title IX case (`title_ix_cases.current_state`) moves only through the transitions below. The state machine service (`api/app/services/state_machine.py`) is the only code that changes state, and the PostgreSQL `BEFORE UPDATE` trigger re-checks the same guards. Rule IDs (CR-xx) point to [COMPLIANCE_RULES.md](COMPLIANCE_RULES.md).

**Status legend:** **spec** = in TECH_SPEC v1.0. **proposed** = drafted Dec 11, 2026 to fill a gap the prototype found; needs Jeremy's review and counsel's review of the transition table (Phase 0 gate).

## States

| State | Meaning | Timed? | Source |
|---|---|---|---|
| `jurisdiction_review` | Formal complaint signed; coordinator checks Title IX jurisdiction and assigns roles | No | spec |
| `investigation` | Notice of allegations sent; investigator gathers and classifies evidence | No (overall "reasonably prompt" time frame, CR-T05) | spec |
| `evidence_inspection_10d` | Parties inspect directly related evidence and may respond in writing | **Yes, ≥10 days** | spec |
| `report_review_10d` | Parties review the investigative report and may respond in writing | **Yes, ≥10 days** | spec |
| `written_qa` | K–12 written question exchange, screened by the decision-maker | No (answer deadlines: OD-6) | spec |
| `appeal_window` | Determination or dismissal issued; either party may appeal until `appeal_window_ends_at` | **Yes, length per OD-3** | proposed name |
| `appeal` | Appeal filed; appeal officer reviews | No | proposed name |
| `closed_archived` | Final. Read-only, 7-year retention clock running | n/a | spec |

The spec names `jurisdiction_review`, `investigation`, `evidence_inspection_10d`, `report_review_10d`, `written_qa` and `closed_archived`. `appeal_window` and `appeal` are the prototype's names for the states after determination; the spec does not name them.

Dismissal is not a state. It is a transition into `appeal_window` with `outcome = 'dismissed'`, because a dismissal is appealable (§ 106.45(b)(8)(i)).

## Diagram

```mermaid
stateDiagram-v2
    [*] --> jurisdiction_review: escalate (T01)
    jurisdiction_review --> investigation: complete-jurisdiction-review (T02, proposed)
    jurisdiction_review --> appeal_window: dismiss (T03, proposed)
    investigation --> evidence_inspection_10d: release-evidence (T04)
    investigation --> appeal_window: dismiss (T03)
    evidence_inspection_10d --> report_review_10d: release-report (T05), after window
    report_review_10d --> written_qa: open-written-qa (T06), after window
    report_review_10d --> evidence_inspection_10d: reopen-evidence (T07, proposed)
    written_qa --> evidence_inspection_10d: reopen-evidence (T07, proposed)
    written_qa --> appeal_window: issue-determination (T08)
    appeal_window --> appeal: file-appeal (T09, proposed)
    appeal_window --> closed_archived: archive (T10, proposed), after window, no appeal
    appeal --> closed_archived: issue-appeal-decision (T11, proposed)
    closed_archived --> [*]
```

`extend-timer` (T12) does not change state. It moves the end of the current timed window.

## Transitions

All paths are under `/api/v1/cases/{id}`. Every transition, on success, writes an audit row (CR-A01) in the same DB transaction. Every guard failure returns HTTP 422 with the listed `code` (CR-E01).

| ID | Endpoint | From → To | Who may trigger | Guards (422 code) | Side effects | Status |
|---|---|---|---|---|---|---|
| T01 | `POST /api/v1/incidents/{id}/escalate` | incident → `jurisdiction_review` | Coordinator | Signed formal complaint attached, signed by complainant (or guardian, § 106.6(g)) or by the coordinator (`FORMAL_COMPLAINT_REQUIRED`). One case per incident (`CASE_ALREADY_EXISTS`) | Creates `title_ix_cases` row, sets `coordinator_id`, `ruleset_version`; incident status `escalated_to_case` | spec |
| T02 | `POST …/transitions/complete-jurisdiction-review` | `jurisdiction_review` → `investigation` | Coordinator | Investigator assigned (`ROLE_UNASSIGNED`); roles conflict-free (`ROLE_CONFLICT`); jurisdiction checklist answered (`JURISDICTION_INCOMPLETE`) | Sends written notice of allegations to all known parties (§ 106.45(b)(2)), records notice IDs | **proposed** |
| T03 | `POST …/transitions/dismiss` | `jurisdiction_review` or `investigation` → `appeal_window` | Coordinator | `dismissal_type` ∈ {mandatory, permissive}; reason category valid for that type (`DISMISSAL_REASON_INVALID`); written rationale non-empty (`RATIONALE_REQUIRED`) | `outcome='dismissed'`; simultaneous dismissal notices with appeal rights (§ 106.45(b)(3)(iii)); sets `appeal_window_ends_at`. Optional clone to a general-conduct record is deferred past the pilot | **proposed** |
| T04 | `POST …/transitions/release-evidence` | `investigation` → `evidence_inspection_10d` | Coordinator, Investigator | State is `investigation` (`INVALID_STATE_TRANSITION`); zero `unclassified` evidence (`UNCLASSIFIED_EVIDENCE_EXISTS`) | `evidence_locked = true`; `evidence_window_ends_at = now + 10d`; notice to parties and advisors | spec |
| T05 | `POST …/transitions/release-report` | `evidence_inspection_10d` → `report_review_10d` | Coordinator, Investigator | `now >= evidence_window_ends_at` (`TIMER_WINDOW_ACTIVE`); decision-maker assigned and party responses marked reviewed (`PREREQUISITE_INCOMPLETE`); report document attached (`REPORT_REQUIRED`, proposed) | `report_window_ends_at = now + 10d`; report sent to parties and advisors | spec |
| T06 | `POST …/transitions/open-written-qa` | `report_review_10d` → `written_qa` | Coordinator, Decision-maker | `now >= report_window_ends_at` (`TIMER_WINDOW_ACTIVE`) | Parties notified they may submit written questions (who: OD-2) | spec |
| T07 | `POST …/transitions/reopen-evidence` | `report_review_10d` or `written_qa` → `evidence_inspection_10d` | Investigator, Coordinator | New evidence uploaded since last release (`NO_NEW_EVIDENCE`); all evidence classified (`UNCLASSIFIED_EVIDENCE_EXISTS`); written reason (`RATIONALE_REQUIRED`) | Supplemental window `now + 10d`; clears `report_window_ends_at`; increments `evidence_release_round`; notices to both parties. PRD edge case "Re-Open Evidence Inspection" | **proposed** |
| T08 | `POST …/transitions/issue-determination` | `written_qa` → `appeal_window` | Decision-maker only | Actor is the assigned decision-maker (`ROLE_FORBIDDEN`); zero `pending_review` questions (`QA_PENDING`); all approved questions answered or marked declined (`QA_UNANSWERED`, proposed); determination has every § 106.45(b)(7)(ii) section (`DETERMINATION_INCOMPLETE`) | `outcome='determination_issued'`; simultaneous determination notices; `appeal_window_ends_at = now + appeal window (OD-3)` | spec (target state name proposed) |
| T09 | `POST /api/v1/cases/{id}/appeals` | `appeal_window` → `appeal` | Complainant, respondent, or a guardian with FERPA rights acting for one | `now < appeal_window_ends_at` (`APPEAL_WINDOW_CLOSED`); at least one of the three grounds (`APPEAL_GROUND_REQUIRED`); appeal officer assigned and conflict-free (`ROLE_UNASSIGNED` / `ROLE_CONFLICT`) | Written notice to the other party; both parties get an equal chance to submit a written statement (deadline: OD-6) | **proposed** |
| T10 | `POST …/transitions/archive` | `appeal_window` → `closed_archived` | System job (or coordinator) | `now >= appeal_window_ends_at` and no appeal filed (`APPEAL_WINDOW_OPEN`) | Determination final (§ 106.45(b)(7)(iii)); `retention_expires_at = closed_at + 2555 days`; row locked | **proposed** |
| T11 | `POST /api/v1/appeals/{appeal_id}/decision` | `appeal` → `closed_archived` | Assigned appeal officer only | Actor is the appeal officer (`ROLE_FORBIDDEN`); decision and rationale present (`RATIONALE_REQUIRED`); statements window closed or both statements received (`APPEAL_STATEMENTS_OPEN`) | Simultaneous written appeal decision; `retention_expires_at`; row locked. Whether "remand" is an option is OD-7 | **proposed** |
| T12 | `POST …/extend-timer` | no state change | Coordinator, Decision-maker | Case in a timed state (`NO_ACTIVE_TIMER`); `reason_category` valid (`EXTENSION_REASON_INVALID`); written reason (`RATIONALE_REQUIRED`); new end later than current end (`EXTENSION_INVALID`) | Moves the current `*_window_ends_at`; writes `timer_extensions` row; simultaneous delay notices with the reason (§ 106.45(b)(1)(v)) | spec |

## Timers

| Timer | Column | Length | Starts | Blocks |
|---|---|---|---|---|
| Timer 1: evidence inspection | `evidence_window_ends_at` | 10 days minimum (§ 106.45(b)(5)(vi)) | T04 or T07 | T05 |
| Timer 2: report review | `report_window_ends_at` | 10 days minimum (§ 106.45(b)(5)(vii)) | T05 | T06 |
| Appeal window | `appeal_window_ends_at` | District policy (OD-3); prototype used 5 days | T03 or T08 | T10; closes T09 |

- Timers are stored as `TIMESTAMPTZ` in UTC and computed as `now + timedelta(days=10)` (calendar days), as in the spec. Whether a district may require business or school days instead is OD-8.
- Timers may be lengthened (T12), never shortened.
- The service reads time from an injected clock so tests can move time.

## Role matrix

| Action | Coordinator | Investigator | Decision-maker | Appeal officer | Party / guardian | Other staff |
|---|---|---|---|---|---|---|
| Submit incident | ✓ | ✓ | ✓ | ✓ | ✓ (parents, per spec) | ✓ |
| Supportive measures, escalate, dismiss, assign roles | ✓ | | | | | |
| Upload and classify evidence | | ✓ | | | | |
| Release evidence / report | ✓ | ✓ | | | | |
| Open written Q&A | ✓ | | ✓ | | | |
| Screen questions, issue determination | | | ✓ | | | |
| Extend timer | ✓ | | ✓ | | | |
| File appeal | | | | | ✓ | |
| Decide appeal | | | | ✓ | | |
| View case | Assigned | Assigned | Assigned (clean-slate view) | Assigned | Own case, gated | Tickets only, no case data |

"Assigned" means the person's ID is in that role column on the case. RLS enforces it (CR-S01).

## Not in the MVP

- Informal resolution (§ 106.45(b)(9)). No state exists for it. Adding it needs a new state, consent capture, and the rule that it is not available for an employee-respondent with a student complainant.
- Live hearings (higher-ed, Phase 3). The `ruleset_version` field leaves room for a `live_hearing` path.
- Consolidation of formal complaints (§ 106.45(b)(4)).
- Emergency removal (§ 106.44(c)) and administrative leave (§ 106.44(d)) are recorded as audit-logged actions, not states. Their screens are not yet designed (OD-9).
