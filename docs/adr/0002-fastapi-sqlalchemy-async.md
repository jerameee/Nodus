# 0002. FastAPI, Pydantic v2 and SQLAlchemy 2.0 async

- **Status:** Accepted (TECH_SPEC v1.0)
- **Date:** 2026-12-11

## Context
The core is a rule-heavy state machine that must be easy to test and type-check, built by one person with an AI coding assistant.

## Decision
Python 3.12+, FastAPI, Pydantic v2 strict models, SQLAlchemy 2.0 async with asyncpg, Alembic migrations, mypy --strict, ruff, pytest. Dependency management with uv (proposed; swap for Poetry if preferred).

## Consequences
- One language for API, jobs and CSV import.
- FastAPI generates OpenAPI; docs/openapi.yaml is the design draft until then.
