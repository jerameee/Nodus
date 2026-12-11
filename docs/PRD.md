# Product Requirements Document (PRD) v2.0

> Converted to Markdown on Dec 11, 2026 from the Google Doc [PRD-Title IX Compliance Platform v2](https://docs.google.com/document/d/1K8LecCrzCHIAHGl1_6Y8f4eEe7HE2D_AT3RJobpwNfM). Text is unchanged apart from formatting. The Google Doc is the source of truth: when it changes, re-export and replace this file. For the solo pilot scope and dates, [PLAN.md](PLAN.md) overrides the 16-week plan and team structure in sections 8 and 9.

**Unified Compliance & Title IX Management Platform (K–12 Edition -> Higher-Ed Expansion)**

| Metadata Field | Specification |
|---|---|
| Document Version | 2.0 (Updated for Microsoft Azure & Python/FastAPI Stack) |
| Date | December 2026 |
| Primary Target Market (Phase 1–2) | U.S. K–12 Public School Districts |
| Secondary Expansion (Phase 3–4) | Higher Education Institutions (Title IX, Clery Act & Title IV Financial Aid) |
| Regulatory Baseline | 34 CFR Part 106 (Restored 2020 Title IX Rule, recodified Sept. 2026), FERPA (34 CFR Part 99), COPPA, PPRA, SDPC NDPA v2.1 |
| Core Technology Stack | Microsoft Azure (US-Only Regions), Python 3.12+ (FastAPI + SQLAlchemy 2.0), PostgreSQL 16, Next.js (TypeScript) |

# 1. Executive Summary & Product Vision

School districts face severe federal liability and Office for Civil Rights (OCR) enforcement risk when managing sexual harassment allegations under Title IX. Most districts still rely on spreadsheets, shared email inboxes, or generic student behavior tools that fail to enforce mandatory statutory timers, role separation, parent/guardian proxy rights, and 7-year record retention.

Product Vision: Build an audit-proof, SIS-integrated compliance suite hosted on Microsoft Azure, starting with K–12 Title IX Case Management & Supportive Measures. Engineered with deterministic Python/FastAPI state-machine guardrails and PostgreSQL triggers, the platform ensures a school district cannot accidentally violate federal due process. Once established in K–12, the platform expands into state bullying/safety reporting (Phase 2), Higher-Ed Title IX & Clery Act reporting (Phase 3), and Title IV Financial Aid compliance (Phase 4).

# 2. Complete Technical Architecture (Microsoft Azure + Python / FastAPI)

## 2.1 High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         CLIENT PRESENTATION LAYER                       │
│  ┌──────────────────────────────────┐ ┌───────────────────────────────┐ │
│  │ Portal A: District Staff Portal  │ │ Portal B: Family/Guardian Hub │ │
│  │ (Next.js on Azure Static Web Apps│ │ (Next.js + Entra External ID  │ │
│  │  or Azure Container Apps)        │ │  Magic-Link / 2FA)            │ │
│  │ • Workspace 1: Staff Intake      │ │ • Workspace 6: Parent/Student │ │
│  │ • Workspace 2: Coordinator Hub   │ │   Status, Notices & Q&A       │ │
│  │ • Workspace 3: Investigator      │ └───────────────┬───────────────┘ │
│  │ • Workspace 4: Decision-Maker    │                 │                 │
│  │ • Workspace 5: Appeal Officer    │                 │                 │
│  └─────────────────┬────────────────┘                 │                 │
└────────────────────┼──────────────────────────────────┼─────────────────┘
                     │ HTTPS (TLS 1.3) / REST + OIDC    │
┌────────────────────▼──────────────────────────────────▼─────────────────┐
│                 PYTHON API & COMPLIANCE ENGINE LAYER                    │
│               (Hosted on Azure Container Apps — US Regions)             │
│  • FastAPI (Python 3.12+ Async) + Pydantic v2 Strict Schema Validation  │
│  • SQLAlchemy 2.0 (Async ORM) + Alembic Migrations                      │
│  • Deterministic State-Machine Service (10-Day Timers & Role Locks)     │
│  • Case-Scoped RBAC & Row-Level Security (RLS) Context Middleware       │
│  • SSO Engine (Microsoft Entra ID, Clever, ClassLink, Google OIDC)      │
│  • Async Workers (Celery + Azure Cache for Redis):                      │
│     ├─ WeasyPrint + pypdf (Watermarked Notices & Evidence Bundles)      │
│     └─ Notification Dispatcher (Azure Communication Services / Postmark)│
└──────┬──────────────────────────────┬───────────────────────────┬───────┘
       │                              │                           │
┌──────▼───────────────┐ ┌────────────▼────────────┐ ┌────────────▼───────┐
│   PRIMARY DATABASE   │ │   ENCRYPTED EVIDENCE    │ │  SIS & DATA PIPELINE│
│  Azure Database for  │ │   Azure Blob Storage    │ │  Celery / Polars   │
│  PostgreSQL 16 (Flex)│ │   (US-Only Regions)     │ │  • OneRoster 1.1/1.2│
│  • Row-Level Security│ │  • Azure Key Vault CMK  │ │  • CSV/XML Parsers  │
│  • BEFORE UPDATE     │ │  • Immutable WORM Policy│ │  • >5% Circuit-Break│
│    Compliance Trigger│ │  • Time-Limited SAS URLs│ │  • No-Contact Watch │
│  • Immutable AuditLog│ │    (Time-Gated Access)  │ │                    │
└──────────────────────┘ └─────────────────────────┘ └────────────────────┘
```

## 2.2 Azure Cloud & Python Backend Specifications

- Compute & Hosting (Azure Container Apps): Deployed exclusively in US-only Azure regions (East US 2 / West US 2) inside an isolated Virtual Network (VNet) with Private Endpoints so databases and storage accounts are never exposed to the public internet.

- Encrypted Evidence Vault (Azure Blob Storage + Key Vault CMK): Configured with Customer-Managed Keys (CMK) in Azure Key Vault (AES-256, tenant-isolated per district) and Immutable Storage (WORM — Write-Once, Read-Many) version-level policies guaranteeing 7-year evidence and audit retention (34 CFR § 106.45(b)(10)).

- Time-Gated Access (Azure User Delegation SAS): Generates short-lived, read-only SAS URLs (15-minute expiry) for parents/guardians strictly when a case is in evidence_inspection_10d or report_review_10d.

- Primary Database (Azure Database for PostgreSQL Flexible Server v16): Zone-redundant high availability, automated encrypted backups, Row-Level Security (RLS), and BEFORE UPDATE compliance triggers.

- Identity & SSO (Microsoft Entra ID): Native SAML 2.0 / OIDC SSO with Microsoft Entra ID, Clever, ClassLink, and Google Workspace, plus Entra External ID for frictionless parent magic-link/2FA login.

- Python Engineering Guardrails: FastAPI + Pydantic v2 strict validation, SQLAlchemy 2.0 (asyncpg), Alembic migrations, mypy --strict static typing in CI/CD, and native Decimal / timezone-aware datetime objects.

## 2.3 Relational Data Model & Dual-Layer Guardrails

| Table / Layer | Core Entities & Purpose | Key Compliance Constraints |
|---|---|---|
| Identity & Org Layer | orgs (District -> School), compliance_persons (decoupled from mutable SIS tables), person_relationships (Student <-> Guardian) | has_ferpa_rights boolean gates guardian portal access & automated notices; decoupled persons survive SIS withdrawals for 7-year retention. |
| Intake & Supportive Measures | incident_reports, supportive_measures | Captures universal K–12 employee actual_knowledge_at; logs accepted vs. declined_by_party with mandatory decline rationale. |
| Grievance State Machine | title_ix_cases, case_participants, case_notices, case_evidence, written_qa_exchanges, case_audit_logs | PostgreSQL BEFORE UPDATE trigger blocks premature transitions (< 10 days), forbids role overlap (Coordinator/Investigator/Decision-Maker/Appeal), and locks closed_archived cases. |

## 2.4 Portal, Workspace & 18-Screen UI/UX Architecture

| Portal / Workspace | Target Users | Screens & Procedural Guardrails |
|---|---|---|
| Portal A — Workspace 1:<br>Staff Intake & Action Hub | All District Employees, Principals, Counselors | 1.1 Quick-Report Intake Form (locks on submit + prints UTC receipt); 1.2 My Operational Action Tickets (stripped of Title IX labels/narratives). |
| Portal A — Workspace 2:<br>Coordinator Command Center | Title IX Coordinator | 2.1 Triage & Intake Queue; 2.2 Supportive Measures & Outreach Tracker; 2.3 Case Initialization & Conflict-Free Role Assigner; 2.4 Compliance Clock & Audit Dashboard. |
| Portal A — Workspace 3:<br>Investigator Workspace | Assigned Investigator (Case-Scoped) | 3.1 Assigned Case Dossier; 3.2 Evidence Vault & Relevance Tagger (Directly Related vs. Relevant); 3.3 Day-10 Release & Response Review. |
| Portal A — Workspace 4:<br>Decision-Maker Workspace | Assigned Decision-Maker (Case-Scoped) | 4.1 Clean-Slate Case Reader; 4.2 K–12 Written Q&A Screening Console (requires written rationale for excluded questions); 4.3 Written Determination Builder. |
| Portal A — Workspace 5:<br>Appeal Officer Workspace | Assigned Appeal Officer (Case-Scoped) | 5.1 Appeal Packet Viewer (scoped to 3 statutory appeal grounds); 5.2 Appeal Decision Issuer (locks case into 7-year archive). |
| Portal B — Workspace 6:<br>Parent / Guardian & Student Hub | Verified Parents/Guardians & Students | 6.1 Case Status & Countdown Tracker; 6.2 Supportive Measures Inbox; 6.3 Time-Gated Watermarked Evidence & Report Viewer; 6.4 Written Q&A Submission & Response Form. |

# 3. Comprehensive Edge Case Coverage

| Domain | Edge Case Scenario | System Behavior & Compliance Resolution |
|---|---|---|
| SIS & Enrollment | Student withdraws or transfers out mid-investigation. | Nightly OneRoster sync sets is_active_in_sis = false and sis_enrollment_status = 'withdrawn', blocks deletion via Legal Hold, preserves records for 7 years, and alerts Coordinator for § 106.45(b)(3) dismissal review. |
| SIS & Custody | Court order revokes a parent's FERPA rights mid-case. | When person_relationships.has_ferpa_rights flips to false, portal access and future automated case_notices are immediately blocked while historical delivery receipts remain preserved. |
| SIS & Safety | Counselor schedules Complainant & Respondent into the same class despite a No-Contact Order. | sis_no_contact_watchdogs checks every nightly enrollments sync. If restricted students share a classSourcedId, an urgent collision alert fires to the Coordinator and Counselor before school starts. |
| SIS Corruption | Corrupted SIS CSV export drops >5% of students overnight. | Stage 1 Ingestion Circuit-Breaker aborts deactivation updates, quarantines the batch in sis_sync_runs (tripped_circuit_breaker), and alerts support engineers. |
| Procedural / Timers | District closes for Winter Break during a 10-day inspection window. | Coordinator uses /extend-timer (reason_category = 'school_break'), extending evidence_window_ends_at, logging an audit event, and sending simultaneous delay notices under § 106.45(b)(1)(v). |
| Procedural / Evidence | New critical evidence surfaces after the 10-day inspection window closed. | Investigator uploads new evidence; system triggers a 'Re-Open Evidence Inspection' workflow that resets a supplemental inspection window so both parties have equal inspection opportunity. |
| Role Neutrality | Small rural district lacks enough administrators for 4 separate grievance roles. | Allows Title IX Coordinator to sign the formal complaint (§ 106.30) and supports onboarding external contracted investigators/decision-makers (legal counsel or regional ESC staff) as external users. |
| K–12 Jurisdiction | Report involves off-campus cyberbullying outside any school program. | Coordinator executes Mandatory Dismissal from Title IX (§ 106.45(b)(3)), sends simultaneous dismissal + appeal notices, and offers a one-click clone into a non-Title IX General Conduct/Bullying record. |

# 4. Detailed Product Roadmap

| Phase | Target Market | Core Deliverables | Exit Criteria |
|---|---|---|---|
| Phase 1: K–12 Title IX MVP<br>(Months 1–4) | U.S. K–12 Public & Charter Districts | • Portal A (Workspaces 1–5) & Portal B (Workspace 6) on Azure<br>• OneRoster 1.1/1.2 REST & CSV Sync + Entra ID/Clever/ClassLink SSO<br>• 10-Day Timers, K–12 Written Q&A Console, Supportive Measures & Action Tickets<br>• SOC 2 Type I + Penetration Test + SDPC NDPA Trust Packet | 3–5 pilot K–12 districts live in production; zero P0/P1 security or timer defects. |
| Phase 2: K–12 Unified Safety & FERPA<br>(Months 5–8) | U.S. K–12 Districts | • State Bullying / Harassment / DASA workflows sharing Screen 1.1 Staff Intake<br>• FERPA Disclosure & Parent Inspection Request Log<br>• Mandatory Staff Title IX & FERPA Training Tracker (§ 106.45(b)(10)) | 15+ paying districts; >=40% of pilot districts expand to Unified Safety suite. |
| Phase 3: Higher Education Expansion<br>(Months 9–13) | 2-Year & 4-Year Colleges, Trade Schools | • Live Hearing Module (advisor cross-examination, audio/transcript storage)<br>• Clery Act Daily Crime Log & Annual Security Report (ASR) auto-aggregation<br>• Ellucian Banner / Colleague / Workday Student connectors | SOC 2 Type II achieved; first 5 higher-ed institutions onboarded. |
| Phase 4: Title IV Financial Aid Compliance<br>(Months 14–20) | Higher Education Institutions | • Student Aid Lifecycle, SAP & Return of Title IV Funds (R2T4) engine<br>• COD/NSLDS XML schema & SAIG mailbox integration<br>• Monthly G5/G6 reconciliation & FTC Safeguards Rule compliance module | Full Third-Party Servicer (TPS) readiness; unified Title IV + Title IX + Clery enterprise suite. |

# 5. Privacy & Compliance Framework

- FERPA ('School Official' Exception — 34 CFR § 99.31(a)(1)): Master Service Agreements establish direct institutional control, strict purpose limitation (zero ad-tech, data brokerage, or AI model training on student PII), and tenant-isolated AES-256 encryption.

- SDPC National Data Privacy Agreement (NDPA v2.1): Pre-configured standard exhibits plus a Statutory Retention Carve-Out Addendum reconciling standard 60-day contract-termination deletion rules with Title IX's mandatory 7-year retention rule (§ 106.45(b)(10)).

- COPPA & PPRA Alignment: District-authorized consent workflow for students under age 13; strict scoping of Q&A and intake forms to due-process adjudication rather than voluntary surveys.

- Azure Security & Zero-Trust Controls: US-only Azure regions (East US 2 / West US 2), TLS 1.3 in transit, Azure Key Vault CMK at rest, Azure Blob Immutable WORM storage, mandatory MFA for compliance staff, and 15-minute idle session timeouts.

- GDPR Readiness: While U.S. K–12 districts are governed by FERPA rather than EU GDPR, the platform incorporates GDPR-grade data minimization, JSON/PDF exportability, and DPAs to support future international/study-abroad programs.

# 6. Risk Assessment & Mitigation Strategies

| Risk Category | Risk Description | Severity | Mitigation Strategy |
|---|---|---|---|
| Regulatory Shift | Federal courts or Department of Education amend Title IX rules again. | High | Build the grievance state machine using a configurable policy engine (toggleable rulesets per academic year: Written_QA vs. Live_Hearing) rather than hardcoding static rules. |
| Procurement Friction | District IT rejects vendor due to lack of SOC 2 Type II or state privacy addenda (NY Ed Law 2-d, CA SOPIPA, IL SOPPA). | High | Complete SOC 2 Type I + independent pen-test prior to MVP launch; enroll in SOC 2 Type II 6-month observation immediately; maintain pre-signed state NDPA templates. |
| Data Breach / PII Leak | Unauthorized exposure of minor sexual harassment records causes severe legal/reputational harm. | Critical | PostgreSQL Row-Level Security (RLS), watermarked time-limited Azure Blob SAS URLs, zero Title IX labels in staff tickets, and automated 24-hour breach notification runbooks. |
| SIS Integration Fragility | Custom district SIS configurations cause duplicate student records or broken guardian links. | Medium | Standardize on 1EdTech OneRoster + Entra/Clever/ClassLink; implement Staging Layer checksums, >5% deletion circuit-breakers, and a self-service sis_sync_conflicts UI. |

# 7. Success Metrics & KPIs

## 7.1 Compliance & Product Efficacy KPIs (Customer Value)

- Statutory Timer Compliance Rate: 100% of active cases enforce full 10-day evidence and report review windows (0 premature transitions).

- Time-to-Outreach ('Actual Knowledge' SLA): Median time from staff incident submission (actual_knowledge_at) to logged guardian supportive-measure outreach < 24 business hours.

- No-Contact Collision Prevention: 100% of SIS schedule overlaps involving active No-Contact Orders flagged within 12 hours of nightly SIS update.

- Staff Intake Adoption: < 90 seconds median completion time for Screen 1.1 Quick-Report form.

## 7.2 Business & Go-To-Market KPIs (Phase 1–2)

- District Procurement Cycle Time: Reduce average security/legal review from 90 days to < 30 days using the pre-built NDPA & Azure Trust Packet.

- Pilot-to-Paid Conversion: >= 80% of Phase 1 pilot districts convert to annual multi-year contracts.

- Net Dollar Retention (NDR): >= 115% in Year 2 via Phase 2 Unified Safety & FERPA add-on modules.

# 8. Resource Requirements & Team Structure (MVP Squad)

- Jeremy Jones- Product Manager / Compliance Lead (1.0 FTE): Owns regulatory mapping (34 CFR Part 106), district pilot discovery, NDPA legal coordination, and UAT sign-off.

- Jeremy Jones- Tech Lead / Senior Full-Stack & Azure Architect (1.0 FTE): Owns Azure Container Apps/VNet architecture, PostgreSQL RLS/triggers, FastAPI state-machine guardrails, and Azure Key Vault/Blob WORM security.

- Jeremy Jones- Senior Python Backend & Integrations Engineer (1.0 FTE): Owns OneRoster 1.1/1.2 REST/CSV sync pipeline, Entra ID/Clever/ClassLink SSO, circuit-breakers, and Celery/WeasyPrint workers.

- Jeremy Jones- Senior Frontend Engineer (1.0 FTE): Owns Next.js Portals A & B, role-switched workspaces, watermarked document viewer, and accessible mobile-first intake UI.

- Jeremy Jones- Product Designer (0.5 FTE / Fractional): Owns UX flows, plain-language parent portal interfaces, and WCAG 2.1 AA accessibility compliance.

- Education Law & Security Advisors (Fractional / Retainer): K–12 Title IX Legal Counsel (reviews notice templates & NDPA 7-year retention addenda) and vCISO / SOC 2 Auditor (guides SOC 2 Type I & pre-launch pen-test).

# 9. Suggested Implementation Timeline (16-Week MVP Plan)

| Sprint / Weeks | Milestone | Key Engineering & Compliance Deliverables |
|---|---|---|
| Weeks 1–2 | Azure Foundation & Security Setup | • Provision US-only Azure Container Apps, VNet, Key Vault CMK, Blob WORM storage, and Azure PostgreSQL 16 + RLS.<br>• Implement SQLAlchemy models, Alembic migrations, and PostgreSQL BEFORE UPDATE compliance trigger.<br>• Engage K–12 Title IX counsel & SOC 2 readiness partner. |
| Weeks 3–5 | Entra SSO & OneRoster Sync Engine | • Build Microsoft Entra ID, Clever, ClassLink, and Google OIDC authentication.<br>• Build Stage 1–3 OneRoster REST/CSV sync pipeline in Python, >5% circuit-breaker, sis_sync_conflicts UI, and sis_no_contact_watchdogs. |
| Weeks 6–8 | Intake, Triage & Supportive Measures | • Ship Workspace 1 (Staff Quick-Report + Action Tickets) and Workspace 2 (Coordinator Triage, Guardian Outreach Logger, Supportive Measures).<br>• Build stripped-down operational task ticket generator. |
| Weeks 9–11 | Case Engine, Timers & Investigation | • Build conflict-free role assigner and Workspace 3 (Investigator Dossier, Evidence Vault, Relevance Tagger).<br>• Implement 10-day Timer #1 & Timer #2 FastAPI endpoints, Azure Blob SAS URL generator, watermarked PDFs, and Good-Cause Extension workflow. |
| Weeks 12–13 | K–12 Written Q&A, Adjudication & Parent Portal | • Ship Workspace 4 (K–12 Written Q&A Screening Console & Determination Builder), Workspace 5 (Appeal Officer), and Portal B (Parent/Guardian Hub). |
| Weeks 14–16 | Audit, Pen-Test & District Pilot Launch | • Complete external penetration test, WCAG 2.1 AA accessibility audit, and SOC 2 Type I examination.<br>• Finalize NDPA Trust Packet and onboard first 3–5 pilot K–12 school districts. |
