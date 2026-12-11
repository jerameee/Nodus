# 0001. Azure US regions with PostgreSQL 16 Flexible Server

- **Status:** Accepted (PRD v2.0, TECH_SPEC v1.0)
- **Date:** 2026-12-11

## Context
District data about minors and sexual harassment allegations must stay in the U.S., be encrypted with keys the district can be told about, and survive 7 years. Districts already trust Microsoft (Entra ID, M365).

## Decision
Host everything in Azure East US 2 / West US 2: Container Apps for the API and jobs, Azure Database for PostgreSQL 16 Flexible Server, Blob Storage with version-level immutability, Key Vault customer-managed keys, private endpoints only.

## Consequences
- PostgreSQL RLS and triggers carry part of the compliance load (ADR 0004).
- Pilot runs single-region with PITR backups; zone-redundant HA is enabled before a second district (PLAN.md).
- No service outside US Azure regions may receive case data, including email and logging providers.
