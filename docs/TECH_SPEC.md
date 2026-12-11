# System & Technical Specification (TSPEC-TIX-K12-AZURE-v1.0)

> Converted to Markdown on Dec 11, 2026 from the Google Doc [Technical Specification-Title IX Compliance Platform v1](https://docs.google.com/document/d/1UmXU4mr_w7wwE4MMYrLmrv-NWAVe7OHyPAu6-FFlqCQ). Text and code are unchanged apart from formatting. The Google Doc is the source of truth: when it changes, re-export and replace this file.
>
> Gaps and proposed additions found since v1.0 live in [DATA_MODEL.md](DATA_MODEL.md), [STATE_MACHINE.md](STATE_MACHINE.md) and [openapi.yaml](openapi.yaml), each marked **proposed**. The pilot slims some infrastructure (no Celery/Redis, Entra ID only, CSV roster import); see [PLAN.md](PLAN.md) and [adr/](adr/).

**Title IX & K–12 Compliance Management Portal (Microsoft Azure + Python / FastAPI Edition)**

| Specification Metadata | Details |
|---|---|
| Document ID & Version | TSPEC-TIX-K12-AZURE-v1.0 |
| Date | December 2026 |
| Target Environment | Microsoft Azure Commercial Cloud (US-Only Regions: East US 2 / West US 2) |
| Backend Stack | Python 3.12+, FastAPI, SQLAlchemy 2.0 (Async), Alembic, Celery, Polars |
| Database & Storage | Azure Database for PostgreSQL 16 (Flexible Server), Azure Blob Storage (WORM + Key Vault CMK), Azure Cache for Redis |
| Frontend & Identity | Next.js 15 (TypeScript) on Azure Static Web Apps; Microsoft Entra ID / Entra External ID / Clever / ClassLink OIDC |

# 1. System Architecture & Azure Infrastructure Topology

This technical specification defines the end-to-end software architecture, database schema, security controls, state-machine guardrails, OneRoster SIS ingestion pipeline, and Azure deployment topology for the K–12 Title IX Management Portal. Yes—including the starter FastAPI + SQLAlchemy project structure and the OneRoster SIS sync & conflict-resolution worker directly inside this specification establishes a single authoritative blueprint for engineering, security auditing (SOC 2 / NDPA), and DevOps provisioning.

## 1.1 Azure VNet-Isolated Topology Diagram

```
┌───────────────────────────────────────────────────────────────────────────────────┐
│                         AZURE EDGE & CLIENT PRESENTATION                          │
│  ┌─────────────────────────────────────┐  ┌────────────────────────────────────┐  │
│  │ Azure Front Door + WAF (OWASP 3.2)  │  │ Identity Providers (OIDC / SAML)   │  │
│  │ • TLS 1.3 Enforcement & DDoS Shield │  │ • Microsoft Entra ID (Staff SSO)   │  │
│  │ • Geo-Fencing (US Traffic Policy)   │  │ • Clever / ClassLink / Google      │  │
│  └──────────────────┬──────────────────┘  │ • Entra External ID (Parent 2FA)   │  │
│                     │                     └─────────────────┬──────────────────┘  │
│  ┌──────────────────▼───────────────────────────────────────▼──────────────────┐  │
│  │ Azure Static Web Apps (Next.js 15 TypeScript Frontend)                      │  │
│  │ • Portal A: District Staff Portal (Workspaces 1–5)                          │  │
│  │ • Portal B: External Family & Guardian Hub (Workspace 6)                    │  │
│  └──────────────────────────────────────┬──────────────────────────────────────┘  │
└─────────────────────────────────────────┼─────────────────────────────────────────┘
                                          │ HTTPS / REST (JWT Bearer + RLS Claims)
┌─────────────────────────────────────────▼─────────────────────────────────────────┐
│                    AZURE VIRTUAL NETWORK (VNet: 10.20.0.0/16)                     │
│  ┌─────────────────────────────────────────────────────────────────────────────┐  │
│  │ Subnet 1: Container Apps Environment (10.20.1.0/24)                         │  │
│  │  ┌──────────────────────────────────┐  ┌─────────────────────────────────┐  │  │
│  │  │ FastAPI Compliance API           │  │ Celery Background Workers       │  │  │
│  │  │ • Python 3.12 / Uvicorn / Gunicorn│ │ • OneRoster Sync & Watchdog     │  │  │
│  │  │ • Pydantic v2 Guardrails         │  │ • WeasyPrint PDF Watermarker    │  │  │
│  │  │ • SQLAlchemy 2.0 (asyncpg)       │  │ • Azure Comm Services Notifier  │  │  │
│  │  └────────────────┬─────────────────┘  └────────────────┬────────────────┘  │  │
│  └───────────────────┼─────────────────────────────────────┼───────────────────┘  │
│                      │ Private Endpoints (Zero Public Internet Exposure)          │
│  ┌───────────────────▼─────────────────────────────────────▼───────────────────┐  │
│  │ Subnet 2: Data & Security Private Endpoints (10.20.2.0/24)                  │  │
│  │  ┌───────────────────────┐ ┌──────────────────────┐ ┌────────────────────┐  │  │
│  │  │ Azure PostgreSQL 16   │ │ Azure Blob Storage   │ │ Azure Cache Redis  │  │  │
│  │  │ • Flexible Server     │ │ • Immutable WORM 7yr │ │ • TLS 1.3 Enabled  │  │  │
│  │  │ • RLS + Audit Trigger │ │ • User Delegation SAS│ │ • Celery Broker    │  │  │
│  │  └───────────────────────┘ └──────────┬───────────┘ └────────────────────┘  │  │
│  │                                       │ CMK Envelope Encryption             │  │
│  │                            ┌──────────▼───────────┐                         │  │
│  │                            │ Azure Key Vault      │                         │  │
│  │                            │ • Tenant AES-256 CMKs│                         │  │
│  │                            └──────────────────────┘                         │  │
│  └─────────────────────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────────────────────┘
```

## 1.2 Core Infrastructure Specifications

| Azure Service | SKU / Configuration | Security & Compliance Role |
|---|---|---|
| Azure Container Apps | Consumption/Dedicated Plan, Min 2 replicas, Auto-scale on HTTP/CPU, VNet-integrated | Hosts FastAPI API and Celery worker containers with Managed Identity (zero hardcoded secrets). |
| Azure Database for PostgreSQL | Flexible Server v16, General Purpose (4 vCores, 16GB RAM), Zone-Redundant HA, Private Endpoint | Primary relational store; enforces Row-Level Security (RLS) and BEFORE UPDATE Title IX triggers. |
| Azure Blob Storage | StorageV2 (ZRS), Version-level Immutability (WORM), Time-based retention (2,555 days / 7 yrs) | Encrypted evidence vault; blocks deletion/modification of uploaded interviews, PDFs, and notices. |
| Azure Key Vault | Premium Tier (HSM-backed), Purge Protection enabled, RBAC authorization | Stores Customer-Managed Keys (CMK) for tenant-isolated AES-256 storage & DB encryption. |
| Azure Cache for Redis | Standard C2, TLS 1.3 enforced, Private Endpoint | Message broker for Celery OneRoster sync tasks and distributed locks preventing duplicate sync runs. |
| Azure Front Door + WAF | Standard/Premium, OWASP Default Rule Set 3.2, Custom TLS 1.3 Policy | Edge DDoS protection, SQLi/XSS filtering, and strict US geographic routing. |

# 2. Database Schema, RLS Policies & State-Machine Guardrails

## 2.1 Complete Relational Table Specifications

| Table Name | Primary & Foreign Keys | Columns & Compliance Constraints |
|---|---|---|
| orgs | id (PK), parent_org_id (FK -> orgs.id) | oneroster_sourced_id (UNIQUE), name, org_type ('district'/'school'), timezone (e.g., 'America/Phoenix'). |
| compliance_persons | id (PK), org_id (FK -> orgs.id) | oneroster_sourced_id (nullable, indexed), state_student_id, person_type ('student'/'staff'/'parent_guardian'/'external'), first_name, last_name, email, is_active_in_sis, sis_enrollment_status ('active'/'withdrawn'/'graduated'). |
| person_relationships | id (PK), student_id (FK), guardian_id (FK) | relationship_type ('parent'/'legal_guardian'), has_ferpa_rights (BOOLEAN DEFAULT true). |
| incident_reports | id (PK), district_id (FK), school_id (FK), reporter_person_id (FK) | actual_knowledge_at (TIMESTAMPTZ NOT NULL), incident_date, incident_location, narrative (TEXT), status ('new'/'outreach_in_progress'/'escalated_to_case'/'closed_supportive_only'/'routed_to_general_conduct'). |
| supportive_measures | id (PK), incident_report_id (FK), case_id (FK nullable), recipient_person_id (FK) | measure_type, description, offered_at, status ('offered'/'accepted'/'declined_by_party'/'active'/'ended'), declined_reason (TEXT). |
| title_ix_cases | id (PK), incident_report_id (FK UNIQUE), coordinator_id, investigator_id, decision_maker_id, appeal_decision_maker_id | case_number (UNIQUE), current_state (ENUM), evidence_locked (BOOLEAN), evidence_window_ends_at, report_window_ends_at, appeal_window_ends_at, retention_expires_at (DATE). |
| case_participants | id (PK), case_id (FK), person_id (FK), represented_party_id (FK) | role ('complainant'/'respondent'/'witness'/'advisor'). |
| case_evidence | id (PK), case_id (FK), submitted_by_person_id (FK) | title, azure_blob_name, relevance_classification ('unclassified'/'directly_related'/'relevant_for_report'/'excluded_privileged'), uploaded_at. |
| written_qa_exchanges | id (PK), case_id (FK), asking_participant_id (FK), target_participant_id (FK) | question_text, is_follow_up, relevance_status ('pending_review'/'approved'/'excluded'), exclusion_rationale (TEXT), answer_text, answered_at. |
| case_audit_logs | id (PK), case_id (FK), incident_report_id (FK), actor_person_id (FK) | action (VARCHAR), metadata (JSONB), created_at (TIMESTAMPTZ NOT NULL). Append-only via DB permissions. |
| sis_sync_runs & sis_sync_conflicts | id (PK), district_id (FK), sync_run_id (FK) | Tracks OneRoster sync metrics, >5% circuit-breaker trips, quarantined duplicate records, and sis_no_contact_watchdogs pairs. |

## 2.2 PostgreSQL Row-Level Security (RLS) & Trigger Guardrails

Every FastAPI request executes SET LOCAL app.current_person_id = '<uuid>' and SET LOCAL app.current_district_id = '<uuid>' inside the database transaction. PostgreSQL RLS policies ensure multi-tenant isolation and prevent unauthorized staff from querying cases they are not assigned to.

```sql
-- Enable Row-Level Security on Title IX Cases
ALTER TABLE title_ix_cases ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_and_role_isolation ON title_ix_cases
USING (
    district_id = current_setting('app.current_district_id')::uuid
    AND (
        coordinator_id = current_setting('app.current_person_id')::uuid
        OR investigator_id = current_setting('app.current_person_id')::uuid
        OR decision_maker_id = current_setting('app.current_person_id')::uuid
        OR appeal_decision_maker_id = current_setting('app.current_person_id')::uuid
        OR EXISTS (
            SELECT 1 FROM case_participants cp
            LEFT JOIN person_relationships pr ON pr.student_id = cp.person_id AND pr.has_ferpa_rights = true
            WHERE cp.case_id = title_ix_cases.id
              AND (cp.person_id = current_setting('app.current_person_id')::uuid
                   OR pr.guardian_id = current_setting('app.current_person_id')::uuid)
        )
    )
);
```

# 3. API Contracts, Authentication & RBAC Enforcement

## 3.1 Authentication & Session Security

- Portal A (District Staff SSO): OIDC Authorization Code Flow with PKCE against Microsoft Entra ID, Clever, ClassLink, or Google Workspace. Issues short-lived HTTP-only, Secure, SameSite=Strict session cookies (15-minute idle timeout; 8-hour max lifetime).

- Portal B (Parent/Guardian & Student Access): Microsoft Entra External ID passwordless email magic-link + SMS/TOTP MFA. Verifies person_relationships.has_ferpa_rights = true on every request.

- Standardized Compliance Violation Contract (HTTP 422): Any attempt to bypass a 10-day timer, assign conflicted roles, or omit an exclusion rationale returns HTTP 422 with {error, code, cfr_citation, message, details}.

## 3.2 Complete REST API Endpoint Catalog

| Method & Path | Allowed Roles | Validation & Compliance Action |
|---|---|---|
| POST /api/v1/incidents | All Authenticated Staff, Parents | Captures universal K–12 actual_knowledge_at (server UTC), locks narrative, issues receipt. |
| POST /api/v1/incidents/{id}/supportive-measures | Coordinator | Logs accommodation offer & generates stripped operational ticket for Campus Principal/Counselor. |
| POST /api/v1/incidents/{id}/escalate | Coordinator | Converts signed formal complaint into title_ix_cases record in jurisdiction_review state. |
| PUT /api/v1/cases/{id}/roles | Coordinator | Assigns Investigator, Decision-Maker, Appeal Officer; enforces 4-way mutual exclusion. |
| POST /api/v1/cases/{id}/transitions/release-evidence | Coordinator, Investigator | Requires 0 unclassified evidence items; locks vault; sets evidence_window_ends_at = NOW() + 10d. |
| POST /api/v1/cases/{id}/transitions/release-report | Coordinator, Investigator | Blocked until NOW() >= evidence_window_ends_at; sets report_window_ends_at = NOW() + 10d. |
| POST /api/v1/cases/{id}/transitions/open-written-qa | Coordinator, Decision-Maker | Blocked until NOW() >= report_window_ends_at; opens K–12 written Q&A phase. |
| PATCH /api/v1/written-qa/{qa_id}/screen | Decision-Maker | Approves question or excludes it (requires non-empty exclusion_rationale). |
| POST /api/v1/cases/{id}/transitions/issue-determination | Decision-Maker Only | Requires 0 pending Q&A items; dispatches simultaneous determination notices; opens appeal window. |
| POST /api/v1/cases/{id}/extend-timer | Coordinator, Decision-Maker | Good-cause delay extension (§ 106.45(b)(1)(v)); logs audit trail & sends simultaneous notices. |
| GET /api/v1/cases/{id}/evidence/{ev_id}/sas-url | Assigned Staff, Gated Parents | Generates 15-min Azure Blob User Delegation SAS URL (parents allowed only during 10-day windows). |

# 4. Starter FastAPI + SQLAlchemy Project Structure & Core Implementation

## 4.1 Repository Directory Tree

```
title_ix_compliance_api/
├── alembic/
│   ├── env.py
│   └── versions/
│       └── 0001_initial_schema_and_triggers.py
├── app/
│   ├── __init__.py
│   ├── main.py                     # FastAPI app, CORS, RLS middleware, global handlers
│   ├── config.py                   # Pydantic Settings (Azure Key Vault, Blob, Postgres)
│   ├── database.py                 # Async SQLAlchemy 2.0 engine & RLS session dependency
│   ├── models/
│   │   ├── __init__.py
│   │   ├── enums.py                # CaseState, EvidenceClassification, SyncStatus
│   │   ├── title_ix.py             # Orgs, CompliancePerson, TitleIXCase, CaseEvidence
│   │   └── sis.py                  # SISSyncRun, SISSyncConflict, NoContactWatchdog
│   ├── schemas/
│   │   ├── transitions.py          # Request/Response & ComplianceViolationDetail schemas
│   │   └── oneroster.py            # Pydantic v2 OneRoster 1.1/1.2 validation schemas
│   ├── services/
│   │   ├── state_machine.py        # Deterministic 10-day timer & role-lock guardrails
│   │   └── azure_storage.py        # Azure Blob User Delegation SAS & WORM legal hold
│   ├── workers/
│   │   ├── celery_app.py           # Celery + Azure Redis configuration
│   │   └── oneroster_sync.py       # 3-Stage SIS ingestion, circuit-breaker & watchdogs
│   └── routers/
│       └── transitions.py          # Explicit state-transition REST endpoints
├── tests/
│   └── test_state_machine.py       # Pytest compliance guardrail verification suite
├── .env.example
├── Dockerfile
└── pyproject.toml
```

## 4.2 Core Guardrail & Storage Code (`state_machine.py` & `azure_storage.py`)

```python
# app/services/state_machine.py
from datetime import datetime, timedelta, timezone
from uuid import UUID
from fastapi import HTTPException, status
from sqlalchemy import select, func
from sqlalchemy.ext.asyncio import AsyncSession
from app.models.enums import CaseState, EvidenceClassification
from app.models.title_ix import TitleIXCase, CaseEvidence
from app.schemas.transitions import ComplianceViolationDetail

class ComplianceViolationException(HTTPException):
    def __init__(self, violation: ComplianceViolationDetail):
        super().__init__(status_code=status.HTTP_422_UNPROCESSABLE_ENTITY, detail=violation.model_dump())

class TitleIXStateMachineService:
    @staticmethod
    async def release_evidence_for_inspection(db: AsyncSession, case_id: UUID, actor_id: UUID) -> TitleIXCase:
        case = await db.get(TitleIXCase, case_id)
        if not case:
            raise HTTPException(status_code=404, detail="Case not found")
        if case.current_state != CaseState.INVESTIGATION:
            raise ComplianceViolationException(ComplianceViolationDetail(
                code="INVALID_STATE_TRANSITION",
                cfr_citation="34 CFR § 106.45(b)(5)(vi)",
                message=f"Cannot release evidence from state '{case.current_state.value}'."
            ))
        unclassified = await db.scalar(select(func.count(CaseEvidence.id)).where(
            CaseEvidence.case_id == case_id,
            CaseEvidence.relevance_classification == EvidenceClassification.UNCLASSIFIED
        ))
        if unclassified and unclassified > 0:
            raise ComplianceViolationException(ComplianceViolationDetail(
                code="UNCLASSIFIED_EVIDENCE_EXISTS",
                cfr_citation="34 CFR § 106.45(b)(5)(vi)",
                message="All evidence items must be classified before starting the 10-day inspection window.",
                details={"unclassified_count": unclassified}
            ))
        now_utc = datetime.now(timezone.utc)
        case.current_state = CaseState.EVIDENCE_INSPECTION_10D
        case.evidence_locked = True
        case.evidence_window_ends_at = now_utc + timedelta(days=10)
        await db.commit()
        await db.refresh(case)
        return case

    @staticmethod
    async def release_investigative_report(
        db: AsyncSession, case_id: UUID, actor_id: UUID, party_responses_reviewed: bool
    ) -> TitleIXCase:
        case = await db.get(TitleIXCase, case_id)
        if not case:
            raise HTTPException(status_code=404, detail="Case not found")
        now_utc = datetime.now(timezone.utc)
        if case.evidence_window_ends_at and now_utc < case.evidence_window_ends_at:
            remaining = int((case.evidence_window_ends_at - now_utc).total_seconds())
            raise ComplianceViolationException(ComplianceViolationDetail(
                code="TIMER_WINDOW_ACTIVE",
                cfr_citation="34 CFR § 106.45(b)(5)(vi)",
                message="Cannot finalize report before the mandatory 10-day evidence inspection window expires.",
                details={"window_ends_at": case.evidence_window_ends_at.isoformat(), "remaining_seconds": remaining}
            ))
        if not case.decision_maker_id or not party_responses_reviewed:
            raise ComplianceViolationException(ComplianceViolationDetail(
                code="PREREQUISITE_INCOMPLETE",
                cfr_citation="34 CFR § 106.45(b)(7)(i)",
                message="Distinct Decision-Maker assignment and party response review confirmation are required."
            ))
        case.current_state = CaseState.REPORT_REVIEW_10D
        case.report_window_ends_at = now_utc + timedelta(days=10)
        await db.commit()
        await db.refresh(case)
        return case
```

# 5. OneRoster SIS Sync & Conflict-Resolution Worker (`app/workers/oneroster_sync.py`)

## 5.1 Three-Stage Ingestion & Legal Hold Rules

- Stage 1 — Staging & >5% Deletion Circuit-Breaker: Validates incoming OneRoster 1.1/1.2 REST or CSV payloads using Pydantic v2. If >5% of active district users are suddenly marked toBeDeleted or omitted from a bulk CSV, the worker trips the circuit-breaker (tripped_circuit_breaker) and halts deactivations.

- Stage 2 — Multi-Key Identity Resolution: Matches records on (district_id, oneroster_sourced_id), falling back to (district_id, state_student_id) if sourcedId rotated during a summer SIS rollover. Ambiguous matches quarantine in sis_sync_conflicts.

- Stage 3 — Legal Hold & No-Contact Collision Watchdog: Students involved in active or 7-year retained Title IX cases are never deleted; withdrawn students are flagged sis_enrollment_status = 'withdrawn' with an alert to the Coordinator. Post-sync, sis_no_contact_watchdogs checks class enrollments to flag any accidental class overlap between restricted students.

## 5.2 Complete Python Worker Implementation (`app/workers/oneroster_sync.py`)

```python
# app/workers/oneroster_sync.py
from datetime import datetime, timezone
from typing import Any
from uuid import UUID
from sqlalchemy import select, func
from sqlalchemy.ext.asyncio import AsyncSession

from app.models.title_ix import CompliancePerson, PersonRelationship, TitleIXCase, CaseParticipant
from app.models.sis import SISSyncRun, SISSyncConflict, NoContactWatchdog
from app.schemas.oneroster import OneRosterUserPayload, OneRosterRelationshipPayload, OneRosterEnrollmentPayload

CIRCUIT_BREAKER_THRESHOLD = 0.05  # Abort if >5% of active district users disappear in one sync

class OneRosterSyncWorker:
    def __init__(self, db: AsyncSession, district_id: UUID):
        self.db = db
        self.district_id = district_id

    async def run_sync(
        self,
        incoming_users: list[dict[str, Any]],
        incoming_relationships: list[dict[str, Any]],
        incoming_enrollments: list[dict[str, Any]],
        sync_type: str = "rest_delta",
    ) -> SISSyncRun:
        sync_run = SISSyncRun(
            district_id=self.district_id,
            sync_type=sync_type,
            started_at=datetime.now(timezone.utc),
            status="running",
        )
        self.db.add(sync_run)
        await self.db.flush()

        # 1. Validate Incoming Payloads via Pydantic
        validated_users = [OneRosterUserPayload.model_validate(u) for u in incoming_users]

        # 2. Circuit-Breaker Check for Mass Deactivations
        total_active = await self.db.scalar(
            select(func.count(CompliancePerson.id)).where(
                CompliancePerson.org_id == self.district_id,
                CompliancePerson.is_active_in_sis.is_(True),
            )
        ) or 0

        to_deactivate = [u for u in validated_users if u.status == "toBeDeleted"]
        if total_active > 50 and (len(to_deactivate) / total_active) > CIRCUIT_BREAKER_THRESHOLD:
            sync_run.status = "tripped_circuit_breaker"
            sync_run.completed_at = datetime.now(timezone.utc)
            sync_run.notes = f"Aborted: {len(to_deactivate)}/{total_active} users marked toBeDeleted (>5% threshold)."
            await self.db.commit()
            return sync_run

        # 3. Identity Resolution & Legal-Hold Enforcement
        created_cnt, updated_cnt, quarantined_cnt = 0, 0, 0
        for u in validated_users:
            result = await self._upsert_person_with_legal_hold(sync_run.id, u)
            if result == "created":
                created_cnt += 1
            elif result == "updated":
                updated_cnt += 1
            elif result == "quarantined":
                quarantined_cnt += 1

        # 4. Sync Parent/Guardian FERPA Relationships
        for rel_raw in incoming_relationships:
            rel = OneRosterRelationshipPayload.model_validate(rel_raw)
            await self._sync_guardian_relationship(rel)

        # 5. Evaluate No-Contact Order Schedule Collisions
        validated_enrollments = [OneRosterEnrollmentPayload.model_validate(e) for e in incoming_enrollments]
        collisions = await self._check_no_contact_collisions(validated_enrollments)

        sync_run.status = "completed"
        sync_run.completed_at = datetime.now(timezone.utc)
        sync_run.created_count = created_cnt
        sync_run.updated_count = updated_cnt
        sync_run.quarantined_count = quarantined_cnt
        if collisions:
            sync_run.notes = f"ALERT: {len(collisions)} No-Contact Order class schedule collisions detected."

        await self.db.commit()
        return sync_run

    async def _upsert_person_with_legal_hold(self, sync_run_id: UUID, u: OneRosterUserPayload) -> str:
        # Primary lookup by oneroster_sourced_id
        person = await self.db.scalar(
            select(CompliancePerson).where(
                CompliancePerson.org_id == self.district_id,
                CompliancePerson.oneroster_sourced_id == u.sourcedId,
            )
        )

        # Fallback lookup by state_student_id (handles summer SIS sourcedId rotations)
        if not person and u.identifier:
            matches = (await self.db.scalars(
                select(CompliancePerson).where(
                    CompliancePerson.org_id == self.district_id,
                    CompliancePerson.state_student_id == u.identifier,
                )
            )).all()
            if len(matches) > 1:
                self.db.add(SISSyncConflict(
                    sync_run_id=sync_run_id,
                    entity_type="user",
                    incoming_payload=u.model_dump(),
                    conflict_reason=f"Multiple persons matched state_student_id={u.identifier}",
                ))
                return "quarantined"
            elif len(matches) == 1:
                person = matches[0]
                person.oneroster_sourced_id = u.sourcedId  # Rebind new sourcedId

        if not person:
            new_person = CompliancePerson(
                org_id=self.district_id,
                oneroster_sourced_id=u.sourcedId,
                state_student_id=u.identifier,
                person_type=u.mapped_person_type,
                first_name=u.givenName,
                last_name=u.familyName,
                email=u.email,
                is_active_in_sis=(u.status == "active"),
                sis_enrollment_status="active" if u.status == "active" else "withdrawn",
            )
            self.db.add(new_person)
            return "created"

        # Existing Person: Enforce Legal Hold if marked toBeDeleted
        if u.status == "toBeDeleted":
            has_case_history = await self.db.scalar(
                select(func.count(CaseParticipant.id)).where(CaseParticipant.person_id == person.id)
            )
            person.is_active_in_sis = False
            person.sis_enrollment_status = "withdrawn"
            if has_case_history:
                # Never purge; flag for Title IX Coordinator § 106.45(b)(3) dismissal review
                person.legal_hold_active = True
        else:
            person.first_name = u.givenName
            person.last_name = u.familyName
            person.email = u.email
            person.is_active_in_sis = True
            person.sis_enrollment_status = "active"

        return "updated"

    async def _sync_guardian_relationship(self, rel: OneRosterRelationshipPayload) -> None:
        student = await self.db.scalar(select(CompliancePerson).where(
            CompliancePerson.org_id == self.district_id,
            CompliancePerson.oneroster_sourced_id == rel.student_sourced_id
        ))
        guardian = await self.db.scalar(select(CompliancePerson).where(
            CompliancePerson.org_id == self.district_id,
            CompliancePerson.oneroster_sourced_id == rel.guardian_sourced_id
        ))
        if not student or not guardian:
            return
        existing = await self.db.scalar(select(PersonRelationship).where(
            PersonRelationship.student_id == student.id,
            PersonRelationship.guardian_id == guardian.id
        ))
        if not existing:
            self.db.add(PersonRelationship(
                student_id=student.id,
                guardian_id=guardian.id,
                relationship_type=rel.relationship_type,
                has_ferpa_rights=(rel.status == "active"),
            ))
        elif rel.status == "toBeDeleted":
            # Immediately revoke automated future notices while preserving historical receipts
            existing.has_ferpa_rights = False

    async def _check_no_contact_collisions(self, enrollments: list[OneRosterEnrollmentPayload]) -> list[dict[str, Any]]:
        # Map class_sourced_id -> set of active student oneroster_sourced_ids
        class_rosters: dict[str, set[str]] = {}
        for enr in enrollments:
            if enr.status == "active" and enr.role == "student":
                class_rosters.setdefault(enr.class_sourced_id, set()).add(enr.user_sourced_id)

        watchdogs = (await self.db.scalars(
            select(NoContactWatchdog).where(
                NoContactWatchdog.district_id == self.district_id,
                NoContactWatchdog.is_active.is_(True),
            )
        )).all()

        collisions: list[dict[str, Any]] = []
        for wd in watchdogs:
            for class_id, roster in class_rosters.items():
                if wd.person_a_sourced_id in roster and wd.person_b_sourced_id in roster:
                    collisions.append({
                        "case_id": str(wd.case_id),
                        "class_sourced_id": class_id,
                        "person_a": wd.person_a_sourced_id,
                        "person_b": wd.person_b_sourced_id,
                    })
        return collisions
```

# 6. Azure Deployment, CI/CD & Disaster Recovery Runbook

## 6.1 CI/CD Pipeline (GitHub Actions -> Azure Container Registry -> Container Apps)

- Stage 1 — Static Analysis & Compliance Unit Tests: Runs ruff check, mypy --strict, and pytest tests/ (verifying all 10-day timer rejections, role conflicts, and OneRoster circuit-breakers pass).

- Stage 2 — Container Build & Vulnerability Scan: Builds multi-stage Python 3.12-slim Docker image, scans via Microsoft Defender for Containers (Trivy), and pushes signed image to Azure Container Registry (ACR).

- Stage 3 — Zero-Downtime Database Migration & Blue/Green Revision: Runs alembic upgrade head via a one-off Azure Container Apps Job inside the VNet, then routes 100% traffic to the new API & Celery worker revisions.

## 6.2 Backup, RPO/RTO & 7-Year Archival Policy

| Metric / Policy | Target Specification | Azure Implementation Mechanism |
|---|---|---|
| Recovery Point Objective (RPO) | <= 5 Minutes | Azure Database for PostgreSQL Point-in-Time Restore (PITR) with continuous WAL archiving to geo-redundant storage (US regions). |
| Recovery Time Objective (RTO) | <= 30 Minutes | Zone-Redundant High Availability (automatic standby failover in < 60 seconds) + Terraform/Bicep Infrastructure-as-Code. |
| Statutory 7-Year Retention | 2,555 Days Post-Closure | Azure Blob Storage version-level Immutable WORM retention lock + PostgreSQL BEFORE UPDATE trigger blocking deletion of closed_archived rows. |
