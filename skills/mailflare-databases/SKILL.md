---
name: mailflare-databases
description: Configure Mailflare DATABASE_URL dialects (D1/SQLite, PostgreSQL, MySQL) and ship schema migrations for all three. Use when changing src/db/schema, drizzle migrations, or connecting Neon, Turso, PlanetScale, or similar.
---

# Mailflare databases

Canonical docs: `docs/databases.md`. Agent rules: `AGENTS.md` (three-dialect requirement).

## Runtime selection

Unset `DATABASE_URL` → D1 on Workers, or a local SQLite file when self-hosted.

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Connection string |
| `DATABASE_DRIVER` | Optional override of the guessed driver |
| `DATABASE_AUTH_TOKEN` | Turso / libSQL |
| `MAILFLARE_DB_DIALECT` | Force dialect for tooling (`sqlite` / `postgres` / `mysql`) |

Examples: `postgres://…`, `mysql://…`, `libsql://…` + auth token, `file:./data/mailflare.db`, `pglite://memory`. Hostnames for Neon / PlanetScale pick HTTP drivers. On Workers prefer a pooler or HTTP driver (one TCP connection per query otherwise).

Set vars **before** the process starts (`npx wrangler secret put DATABASE_URL` on Cloudflare). Setup only initializes an **empty** database.

## Schema and migrations (contributors)

One schema: `src/db/schema/index.ts` (kit in `schema/kits.ts`). Representation is portable: timestamps as seconds `bigint`, booleans native, MySQL indexed text as VARCHAR.

Any schema change needs **all three** migrations in the same change:

```bash
npm run db:generate        # drizzle/migrations (SQLite / D1)
npm run db:generate:pg     # drizzle/migrations-pg
npm run db:generate:mysql  # drizzle/migrations-mysql
npm run db:bundle          # src/lib/migrations/bundle*.json — commit these
```

| Dialect | Directory | Ledger |
| --- | --- | --- |
| SQLite | `drizzle/migrations` | `d1_migrations` |
| PostgreSQL | `drizzle/migrations-pg` | `mailflare_migrations` |
| MySQL | `drizzle/migrations-mysql` | `mailflare_migrations` |

PostgreSQL/MySQL start from `0000_baseline` + hand-written `0001_triggers_and_seeds`. Never edit an already-applied migration; add a new one.

If the change touches `messages`, `folders`, `mailboxes`, or `mailbox_aliases` behaviour that SQLite keeps with triggers (JMAP change log, `trashed_at`, FTS), add matching trigger SQL to new PG and MySQL migrations.

New persisted tables: update `BACKUP_TABLES` / `INTERNAL_TABLES` in `src/lib/backups/export.ts`, groups in `table-groups.ts`, and `DatabaseBackupTable` in `types.d.ts`.

## Portable SQL

Use helpers in `src/db/sql.ts` and `src/db/introspect.ts`. Avoid:

- Bare `0`/`1` as boolean predicates (`WHERE 1 = 0`)
- `x = 0` on boolean columns (use `NOT x`)
- `||` string concat on MySQL (`concatText`)
- Unquoted reserved words (`key`, `read`, `repeat`, `change`)
- Raw `ON CONFLICT … DO UPDATE SET col = col + 1` (use drizzle `onConflictDoUpdate`)

Match driver errors with `src/lib/database-errors.ts` (`isMissingTableError`, `isMissingColumnError`).

## Verify

```bash
node --test tests/*.test.mjs   # includes tests/database-dialects.test.mjs
MAILFLARE_DB_DIALECT=postgres npm run db:smoke -- pglite://memory
MAILFLARE_DB_DIALECT=mysql npm run db:smoke -- mysql://root:pw@127.0.0.1:3306/mailflare
```

Apply: Admin → Settings, `/api/setup/prepare`, `npm run db:migrate:local` / `:remote` (D1), or self-hosted startup for non-SQLite.
