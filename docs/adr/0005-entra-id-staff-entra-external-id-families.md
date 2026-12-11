# 0005. Entra ID for staff, Entra External ID for families

- **Status:** Proposed for pilot (OD-14). PRD lists Entra ID, Clever, ClassLink and Google
- **Date:** 2026-12-11

## Context
Supporting four staff IdPs costs 40–60 hours before any district needs them.

## Decision
Pilot staff sign in with Microsoft Entra ID only (OIDC + PKCE). External contracted investigators are Entra B2B guests. Parents and guardians use Entra External ID passwordless magic link plus MFA. Add Google only if the pilot district runs Google Workspace.

## Consequences
- Auth code goes behind an interface so Clever/ClassLink/Google can be added later.
- Student sign-in depends on OD-1.
