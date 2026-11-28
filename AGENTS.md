# mr-vh Project Agent Instructions

## BLUF
- Static multi-project site + domain migration hub for mrvh.ONLINE/.ORG/.INFO/.STORE. Treat migration as ops-critical: no DNS/NS/email changes without explicit confirmation of target values and rollback plan.

## Scope & Paths
- Root: `~/Projects/mr-vh/`
- Projects: `projects/leviathan/`, `projects/panic-trader/`, `projects/closet-ai/`
- Key docs: `mrvh-domain-migration.md`, `MRVH_PROJECT_EXPORT.md` (placeholder)
- Entry: `index.html`, assets in `assets/`, scripts in `js/` and `scripts/`

## Operating Rules
- Autonomous for reversible work: edit/copy/build/verify locally, fix broken paths, update docs.
- Ask before irreversible/external side effects: Ionos nameserver swaps, Cloudflare zone/DNS/MX edits, domain transfers, deletions, secret exposure.
- Migration checklist discipline: export existing DNS/MX/TXT before NS cutover; verify propagation and SSL mode; confirm `/assets/` and `/js/` paths resolve post-deploy.
- Keep cross-project links valid (leviathan <-> panic-trader <-> index).
- No secrets in repo; do not commit credentials or tokens.

## Quality Gates
- Before claiming deploy-ready: verify local paths, links, and asset references; note any unverified external state (CF nameservers, Ionos records, propagation). Report blockers with exact next action.