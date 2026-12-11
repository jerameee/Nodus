# 0003. Next.js 15 with TypeScript for both portals

- **Status:** Accepted (TECH_SPEC v1.0); component library choice open (Phase 0)
- **Date:** 2026-12-11

## Context
18 screens across two portals, WCAG 2.1 AA required, one developer.

## Decision
Next.js 15, TypeScript strict, an off-the-shelf accessible component library (choose in Phase 0; PLAN assumption A7). No custom design system for the pilot.

## Consequences
- Screens that share data may share pages (PLAN: 18 functions, fewer pages).
- Accessibility testing with axe plus manual keyboard and screen-reader checks.
