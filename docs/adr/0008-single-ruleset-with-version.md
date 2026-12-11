# 0008. One ruleset behind a ruleset_version field

- **Status:** Proposed (PLAN.md)
- **Date:** 2026-12-11

## Context
PRD risk table wants toggleable rulesets per academic year (written Q&A vs live hearing). Title IX rules have changed repeatedly.

## Decision
Ship one ruleset, `2020-k12-written-qa`. Every case stores `ruleset_version`; the state machine looks up its transition table by that value.

## Consequences
- Adding a ruleset later is new code plus data, not a schema change.
- An open case keeps the ruleset it started under.
