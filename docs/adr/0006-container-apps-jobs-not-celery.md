# 0006. Container Apps scheduled jobs instead of Celery and Redis for the pilot

- **Status:** Proposed (PLAN.md slimmed scope)
- **Date:** 2026-12-11

## Context
The spec uses Celery on Azure Cache for Redis for sync, PDFs and notices. The pilot workload is a few cases a month.

## Decision
Use Azure Container Apps jobs (scheduled and on-demand) for timer sweeps, notice dispatch, PDF watermarking and CSV import. No Redis.

## Consequences
- Less infrastructure and cost. Job code stays plain functions so moving to Celery later is a wrapper change.
- Notices must be idempotent (use `case_notices.batch_id`) because jobs can retry.
