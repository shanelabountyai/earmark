# CLAUDE.md — Earmark

Build-log #23: multi-tenant marketing budget and agency-spend governance. Each client company is an org with its own SSO; agency staff are `guest` members of each client they serve. Synthetic data only. Clone of saas-foundation (see `FOUNDATION_VERSION`), port 7600.

**Live:** https://earmark.labintelligence.co (demo at `/demo`). Merging to `main` is a production deploy: Vercel builds `main` and runs `prisma migrate deploy`.

## Read first
1. `NEXT.md` — session state; the top section is the latest run.
2. `prd-earmark.md` — what to build, and the **decision log (D-1 onward, the table in this file)**. A decision there outranks anything else in the repo.
3. `docs/prds/` — open PRDs. `docs/design/HANDOFF.md` — design calls. `docs/audits/` — reviews.
4. `FOUNDATION_SPEC.md` and `FOUNDATION_PATCHES.md` — what the template owns and what this clone changed.

## Decisions: where they live and how to add one
- Every product or run decision gets the next `D-` number in the `prd-earmark.md` table: what was decided, the options, who decided it and when ("Shane, YYYY-MM-DD" or "Claude, default").
- If a question is already answered in the table, follow it. Do not ask Shane again.
- When Shane decides something in chat, the next session in this repo records it here before building on it.

## Run policy
- Branch + PR. **Never merge**: `main` deploys to production, so every PR waits for Shane.
- Never push to `main`, never force-push, never change Vercel settings, env vars or secrets.
- Template-owned paths are never edited here; `npm run foundation:drift` enforces it.
- End every session by updating `NEXT.md`: built, decided, left open, gate output.

## Commands
`npm test` · `npm run test:engines` · `npm run test:e2e` · `npm run lint` · `npm run typecheck` · `npm run seed:demo` · `npm run foundation:status` · `npm run foundation:drift`
