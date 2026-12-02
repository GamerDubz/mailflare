---
name: mailflare-contribute
description: Contribute code to the Mailflare repository — local dev, design system, agent decision rules, tests, and PR expectations. Use when editing this codebase, adding UI, or opening a pull request.
---

# Contribute to Mailflare

Follow `AGENTS.md` and `CLAUDE.md`. Architecture overview lives in `CLAUDE.md`; do not contradict decisions already in the tree without explicit approval (see “Never override a past decision”).

## Local development

```bash
cp .dev.vars.example .dev.vars
npm install
npm run db:migrate:local
npm run dev          # Vite + vinext on :3000
```

Useful commands:

| Command | Purpose |
| --- | --- |
| `npm run lint` | `vp lint` (Oxlint + design-system rules) |
| `npm run build` | vinext Worker build |
| `npm run db:bundle` | Pack SQL + docs bundles before app load |
| `node --test tests/*.test.mjs` | Unit tests (pass the glob on Node 24) |
| `npx tsc --noEmit` | Real typecheck (`ignoreBuildErrors` is on for builds) |

`getEnv()` / `getDb(env)` are the binding entry points. Tabs for indentation; `@/*` → `src/*`.

## UI

- Components from `@/design-system`; icons from `@/components/icons`.
- No raw `<button>` / `<input>` / `<textarea>` / `<select>`; no `@radix-ui/*` outside `src/design-system`.
- Tokens only (`text-fg-muted`, `bg-surface`, `zLayer`) — no palette/arbitrary colour or spacing.
- Read `src/design-system/DESIGN_SYSTEM.md` before inventing UI. Add migrated files to `lint.config.ts` when done.

## Schema / mail / MCP changes

- Schema: skill `mailflare-databases` (all three dialects + backup lists).
- Inbound pipeline: Worker `email` → R2 → queue → `processInboundMessage`; do not parse MIME in the email handler.
- Routing: `routing_rules.scope` is `domain` (resolve address) or `mailbox` (after delivery) — set it explicitly.
- JMAP / DAV change logs are trigger-maintained; never write those tables from app code.
- MCP tools live under `src/lib/mcp/`; HTTP route is `src/app/mcp/route.ts`.

## Pull requests

Use `.github/pull_request_template.md`: issue link, approach, demo (screenshot for UI, N/A for docs), and how you tested. Commit messages in this repo are short human summaries, often `feat(area): …` / `fix(area): …` / `docs: …`.

If the change overrides a past decision and was approved, start the PR body with:

`**Override past decision**: <before> (<PR or commit if found>) → <after, why>`
