# Glossary

Terms as used in Nodus. Regulatory definitions are paraphrased from 34 CFR § 106.30 (2020 rule) unless noted; the regulation text governs.

## People and roles

- **Complainant:** the person alleged to be the victim of conduct that could be sexual harassment.
- **Respondent:** the person reported to have done that conduct.
- **Party:** the complainant or the respondent.
- **Witness:** a case participant who is not a party.
- **Advisor:** a person of a party's choice who may help them; in K–12 often a parent or attorney. Stored as a case participant with `represented_party_id`.
- **Parent / guardian:** may act on behalf of a student party (§ 106.6(g)). In Nodus, only while `has_ferpa_rights = true`.
- **Eligible student:** a student who has turned 18 or attends postsecondary school; FERPA rights move to them (§ 99.3, § 99.5). See OD-10.
- **Title IX Coordinator:** the district employee who coordinates compliance, receives reports, offers supportive measures, and may sign a formal complaint.
- **Investigator:** gathers evidence and writes the investigative report.
- **Decision-maker:** screens written questions and issues the written determination. Cannot be the coordinator or the investigator.
- **Appeal officer** (`appeal_decision_maker_id`): decides appeals. Cannot be the decision-maker, investigator or coordinator.
- **Four-way role separation:** Nodus's rule that the four roles above are four different people on a case. Stricter than the 2020 rule for coordinator vs investigator (OD-4).
- **Actual knowledge:** notice to a person with authority. In K–12, notice to any employee counts. Stored as `actual_knowledge_at`.

## Process

- **Sexual harassment (Title IX):** quid pro quo by an employee; unwelcome conduct so severe, pervasive and objectively offensive that it denies equal access; or sexual assault, dating violence, domestic violence or stalking.
- **Education program or activity:** locations, events or circumstances where the district has substantial control over the respondent and the context. Conduct outside it must be dismissed from Title IX (it may go to the general conduct process).
- **Supportive measures:** free, non-disciplinary, non-punitive individualized services offered to either party with or without a formal complaint (schedule changes, escorts, counseling, no-contact directives, etc.).
- **Formal complaint:** a document signed by the complainant (or guardian) or the coordinator, alleging sexual harassment and asking the district to investigate. Starts a case.
- **Grievance process:** the § 106.45 procedure from formal complaint to final determination.
- **Jurisdiction review:** Nodus's first case state, where the coordinator confirms Title IX applies and assigns roles.
- **Notice of allegations:** written notice to known parties of the allegations and the process (§ 106.45(b)(2)).
- **Directly related evidence:** all evidence directly related to the allegations, including what the district won't rely on. Shown to parties during evidence inspection.
- **Relevant evidence:** evidence summarized in the investigative report. `relevant_for_report` in Nodus.
- **Privileged:** records protected by a legal privilege (e.g. medical or counseling records) that cannot be used without written consent. `excluded_privileged` in Nodus; never shown to parties.
- **Evidence inspection window (Timer 1):** at least 10 days for parties to review directly related evidence and respond in writing.
- **Report review window (Timer 2):** at least 10 days for parties to review the investigative report and respond before a determination.
- **Written Q&A:** the K–12 alternative to a live hearing: each party may submit written relevant questions for the other party and witnesses, with limited follow-up. The decision-maker explains any exclusion.
- **Rape shield:** questions and evidence about a complainant's sexual predisposition or prior sexual behavior are not relevant, with two narrow exceptions.
- **Standard of evidence:** preponderance of the evidence or clear and convincing evidence; the district picks one and uses it for all cases (OD-3).
- **Determination regarding responsibility:** the decision-maker's written decision, with the sections listed in § 106.45(b)(7)(ii).
- **Dismissal:** mandatory (not harassment as defined, not in the program, not in the U.S.) or permissive (complainant withdraws, respondent leaves, evidence can't be gathered). Appealable.
- **Appeal grounds:** procedural irregularity that affected the outcome; new evidence not reasonably available earlier; conflict of interest or bias of the coordinator, investigator or decision-maker.
- **Good cause delay:** a temporary, limited extension of a time frame with written notice and reason (§ 106.45(b)(1)(v)).
- **Informal resolution:** a voluntary alternative to investigation (e.g. mediation). Not in the MVP.
- **Emergency removal:** removing a respondent after an individualized safety and risk analysis (§ 106.44(c)). Not yet designed (OD-9).

## System

- **Case state:** `title_ix_cases.current_state`. See STATE_MACHINE.md.
- **Transition:** an explicit endpoint that moves a case between states.
- **Compliance violation:** a request blocked by a rule, returned as HTTP 422 with a CFR citation.
- **Action ticket:** an operational task for a principal or counselor generated by a supportive measure, stripped of Title IX labels and narrative.
- **Clean-slate view:** the decision-maker's case view, without intake and triage material (OD-12).
- **SAS URL:** an Azure Blob shared access signature link; Nodus issues user delegation SAS links valid 15 minutes.
- **WORM:** write once, read many. Blob immutability policy that blocks edits and deletes for the retention period.
- **Legal hold:** flag that blocks deletion of a person or record with case history.
- **Retention:** 7 years (2,555 days) after case closure (§ 106.45(b)(10)).
- **RLS:** PostgreSQL row-level security.
- **OneRoster:** 1EdTech standard for roster data from a student information system (SIS). `sourcedId` is its record ID.
- **Circuit breaker:** import stops deactivations when more than 5% of active users would disappear in one run.
- **NDPA:** Student Data Privacy Consortium National Data Privacy Agreement, v2.1.
- **School official exception:** FERPA § 99.31(a)(1), which lets a district share records with a vendor under its direct control for a legitimate educational interest.
- **Bellhaven Unified School District:** the fictional district used for all demo and test data.
