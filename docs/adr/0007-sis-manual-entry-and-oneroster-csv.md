# 0007. Manual roster entry plus OneRoster CSV import for the pilot

- **Status:** Proposed (OD-15)
- **Date:** 2026-12-11

## Context
Live OneRoster REST sync and the no-contact watchdog cost 80–100 hours and need district API access.

## Decision
Pilot supports manual person/guardian entry and OneRoster 1.1/1.2 CSV import, keeping Stage 1 (>5% circuit breaker), Stage 2 (sourcedId then state ID matching, conflicts list) and the legal hold from Stage 3. REST sync and the class-collision watchdog come after the pilot.

## Consequences
- `sync_type = 'csv_import'`; the worker code from TECH_SPEC section 5 is reused with a CSV front end.
- No-contact schedule collisions are not detected automatically during the pilot.
