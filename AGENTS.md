# AGENTS.md — clixen-agent-skills

This repo is the catalog of agent skills for Clixen (the hosted, multi-tenant AI agent). Skills follow the Agent Skills Open Standard and are installed with the skills CLI (`npx skills add clixen/agent-skills`, optionally `--skill <name>`). First-party skills live in `skills/`; skills mirrored from upstream providers live in `vendor/` and are namespaced. (Source: README.md.)

## Layout

- `skills/` — first-party skills (e.g. `research_brief`, `fact_check`, `inbox_triage`, `web_navigate`, `code_review`).
- `vendor/` — upstream skills mirrored from the repos listed in `sources.yml` (Supabase, Neon, Vercel, NVIDIA, Google Workspace, ...).
- `scripts/sync.py` — the sync pipeline. `runtime-coverage.yml` records which vendored skills this runtime can execute directly and which run from a documented composition instead.

## Working in this repo

- Do not edit `vendor/` by hand. It is re-mirrored daily by `.github/workflows/sync.yml`; manual sync is `python scripts/sync.py` (preview with `--dry`).
- There is no test suite documented in this repo yet — ask Jim before inventing one.

## Standing rules

- Never push to main or deploy without Jim's explicit word for that action.
- **Pre-merge supersession & coherence review:** mergeability (clean merge + green CI) is necessary, never sufficient. Before merging any branch or PR, check the candidate against current main and parallel work from other sessions/platforms: no duplication of what main already does, no superseded approach (when two implementations solve the same problem, the better one wins and the other closes as superseded), no obsolescence from intervening changes, coherence with the codebase's established direction, and net positive value. Branches are candidates competing on merit, not a queue drained in order of mergeability.
- This is a starter document, created Dec 3, 2026. Grow it as clixen-agent-skills's real conventions get recorded; replace anything here that the project itself contradicts.
