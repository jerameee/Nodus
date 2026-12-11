# Open decisions

These are Jeremy's to decide. Claude Code must not pick a value for any of them. Build the affected code so the value is configurable or easy to change, or stop and ask. When one is decided, move it to the "Decided" list with the date and write an ADR if it shapes the architecture.

## Product and compliance (raised by the prototype, Dec 11, 2026)

| ID | Question | Affects | Notes |
|---|---|---|---|
| OD-1 | Do students log in to the family hub (Portal B)? If so, from what age? | Portal B auth, COPPA consent (CR-F03), RLS, screens 6.1–6.4 | PRD names "Parent/Guardian & Student Hub". Under-13 needs district-authorized consent |
| OD-2 | Who may submit K–12 written questions: the party, the party's advisor, a parent or guardian, or some combination? | `written_qa_exchanges.submitted_by_person_id`, screen 4.2 and 6.4, CR-Q01 | § 106.45(b)(6)(ii) says "each party"; § 106.6(g) lets a guardian act for a party |
| OD-3 | Are the appeal window and the standard of evidence set per district, or fixed by Nodus? | `orgs.settings`, T08, CR-Q06 | The rule requires the district to choose a standard and apply it consistently. Prototype used a 5-day appeal window |
| OD-4 | In a small district, may the coordinator also act as investigator? | CR-R03, role assigner (screen 2.3), DB trigger | The 2020 rule bars the decision-maker from being the coordinator or investigator, but does not bar coordinator = investigator. The spec forbids all four overlaps. PRD edge case suggests external contracted staff instead |

## Smaller design questions found while drafting

| ID | Question | Affects |
|---|---|---|
| OD-5 | Exact supportive-measure type list and who receives the action ticket | `supportive_measures.measure_type`, screen 2.2 |
| OD-6 | Deadlines for answering written questions, submitting appeal statements, and follow-up question rounds | `answer_due_at`, `statements_due_at` |
| OD-7 | Appeal outcomes: affirm and reverse only, or also modify and remand (send back)? | `appeals.decision`, T11 |
| OD-8 | Do 10-day windows count calendar days (spec) or may a district choose school days? | Timer math, CR-T02, CR-T04 |
| OD-9 | Do emergency removal (§ 106.44(c)) and administrative leave (§ 106.44(d)) need screens in the MVP? | Coordinator workspace |
| OD-10 | What happens when a student party turns 18 mid-case (FERPA rights move to the student)? | Guardian access, CR-F02 |
| OD-11 | Which internal details families see, and plain-language stage names for Portal B | Screen 6.1 |
| OD-12 | What the decision-maker's clean-slate view hides (prototype: intake narrative, triage notes, supportive-measure history) | CR-R07, screen 4.1 |

## Plan and business defaults (from PLAN.md; defaults are in use until Jeremy decides)

| ID | Question | Current default |
|---|---|---|
| OD-13 | SOC 2 Type I timing | Readiness and pen test before pilot, Type I after go-live |
| OD-14 | Staff sign-in providers for the pilot | Entra ID only (ADR 0005) |
| OD-15 | SIS for the pilot | Manual entry plus OneRoster CSV import (ADR 0007) |
| OD-16 | Pilot terms and pricing | Free or discounted pilot converting to paid annual contract |
| OD-17 | Pilot state | One whose privacy addendum counsel has reviewed |
| OD-18 | Names of counsel, vCISO and backup engineer | TBD |
| OD-19 | Repo layout: one Next.js app with two route groups, or two apps for Portal A and B | One app (ADR 0010, proposed) |

## Decided

- 2026-12-11: Portal B (family hub) stays in the first pilot.
- 2026-12-09: First market is K–12 districts and charter networks together.
