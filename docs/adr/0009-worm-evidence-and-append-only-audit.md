# 0009. WORM Blob for evidence and notices, append-only audit table

- **Status:** Accepted (PRD, TECH_SPEC)
- **Date:** 2026-12-11

## Context
§ 106.45(b)(10) requires 7-year records; districts and OCR must trust that records were not altered.

## Decision
Evidence files and notice PDFs go to a Blob container with version-level immutability and 2,555-day time-based retention. `case_audit_logs` is insert-only by grant and trigger, with a proposed hash chain. Retention runs from case closure.

## Consequences
- Mistaken uploads cannot be deleted; they are classified and hidden instead.
- Test and dev environments use a non-locked container so test data can be cleaned up. Never set a locked policy in dev.
- NDPA's 60-day deletion needs the retention carve-out addendum (CR-D06).
