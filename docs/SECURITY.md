# Security

Nodus stores sexual harassment records about minors. A leak harms children and ends the company. This file sets the rules for code and operations. Report suspected vulnerabilities privately to the maintainer, not in a public issue.

## Data classification

| Class | Examples | Rules |
|---|---|---|
| **Restricted** | Incident narratives, evidence files, determinations, Q&A, party responses, notices, appeal statements | Encrypted at rest with Key Vault CMK; RLS; never logged; never in fixtures, prompts, screenshots, error messages or analytics |
| **Confidential** | Names, emails, DOB, state IDs, guardian links, roles on a case | Same as restricted, except names may appear in the UI to authorized users |
| **Internal** | IDs, state names, timestamps, counts | May appear in logs and metrics |

## Threat model (summary)

| Threat | Example | Main controls |
|---|---|---|
| Unauthorized staff access | A teacher or principal browses cases | RLS on role columns (CR-S01); tickets carry no case data (CR-I08); access logged |
| Cross-tenant leak | Bug returns another district's rows | `district_id` in every RLS policy (CR-S02); per-district CMK; cross-tenant tests |
| Guardian without rights | Non-custodial parent after a court order | `has_ferpa_rights` checked per request (CR-F01) |
| Evidence exfiltration | Party shares a link | 15-min SAS, watermark with viewer identity, window-gated (CR-S03), every issue logged |
| Record tampering | Someone edits dates or deletes evidence | Append-only audit with hash chain; WORM Blob; DB triggers; archived cases immutable |
| Account takeover | Phished coordinator | Entra MFA required for compliance staff; 15-min idle, 8-hr max sessions |
| Injection / XSS / CSRF | Malicious narrative text | Pydantic strict input; parameterized SQL only (SQLAlchemy); React escaping, no `dangerouslySetInnerHTML`; SameSite=Strict cookies; CSP |
| Malicious upload | Malware in evidence file | Type and size allow-list; malware scan (Defender for Storage) before release; files served only via SAS, never inline from the app origin |
| Secret leak | Key in repo | Managed identity + Key Vault; secret scanning and push protection on the repo |
| Insider / single admin | One person holds all keys | Break-glass account with sealed credentials; IaC; named backup engineer before real data |

## Rules for code

- **No real data outside production.** Dev, test, CI and demos use synthetic Bellhaven data only. Never paste real case content into an AI tool, issue, PR or chat.
- **Logging:** structured JSON; log IDs and codes, never names, emails, narratives, question text, file names of evidence or request bodies. Scrub exception messages before logging.
- **Errors to clients:** 422 compliance bodies carry rule codes and IDs only. 500s return a request ID, nothing else.
- **AuthZ in two places:** FastAPI dependency checks the role, RLS checks the row. Never connect as a role with `BYPASSRLS` from request code. Migrations use a separate owner role.
- **Secrets:** only via Key Vault and managed identity. `.env.example` lists names with fake values. Never commit `.env`, keys, connection strings or SAS tokens.
- **Dependencies:** pinned lockfiles; Dependabot; container scan in CI.
- **Files:** store under random blob names, never user-supplied names. Compute SHA-256 on upload.
- **Time-limited access:** SAS expiry 15 minutes, read-only, user delegation keys (no account keys).
- **Sessions:** HTTP-only, Secure, SameSite=Strict; rotate on sign-in; 15-minute idle, 8-hour absolute.
- **Transport:** TLS 1.2+ everywhere, TLS 1.3 where Azure supports it; HSTS.
- **PII minimization:** collect only what the process needs; no tracking or ad scripts in either portal.
- **AI and analytics:** no student data used to train models or sent to third-party analytics (CR-F04).

## Operations

- US-only Azure regions; private endpoints for Postgres, Storage, Key Vault.
- Backups: PITR on Postgres; restore drill before pilot and each year.
- Breach response: runbook with a 24-hour district notification target, plus state law timelines in the district's NDPA.
- Access reviews: quarterly review of who holds Azure, GitHub and Entra admin roles.
- Pen test of both portals before real data (PLAN Phase 6).

## Repository visibility

This repository holds product and security design. Keep it private unless Jeremy decides otherwise, and never commit customer data, contracts, pricing or credentials to it.
