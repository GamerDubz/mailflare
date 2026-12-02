---
name: mailflare-deploy
description: Deploy or reinstall Mailflare on Cloudflare Workers, Docker, or Vercel. Use when the user asks to install Mailflare, run npm run deploy, set CF_TOKEN, configure wrangler bindings, or finish /setup.
---

# Deploy Mailflare

Read `README.md` and the platform guide before changing anything:

- Cloudflare: `docs/deploy-cloudflare.md`
- Docker: `docs/deploy-docker.md`
- Vercel: `docs/deploy-vercel.md`
- Shared config (storage, updates, licensing): `docs/deployment.md`

## Secrets

Never print, commit, or pass API tokens as command-line arguments. Ask for them through a secret input.

| Secret | Purpose |
| --- | --- |
| Deployment token | Wrangler only (`CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID`) |
| Runtime `CF_TOKEN` | Worker secret used by the app for DNS and Email Routing |

`CF_TOKEN` needs zone DNS / zone settings / Email Routing Rules edit on the domains you connect, plus Email Sending edit on the account if Cloudflare sends mail. Details: `docs/deploy-cloudflare.md#1-create-cf_token`.

## Cloudflare (default)

1. Keep the Worker name exactly `mailflare`. Renaming breaks Email Routing rules that target `CF_EMAIL_WORKER_NAME` (default `mailflare`).
2. Create or reuse D1 database `mailflare`, R2 bucket `mailflare-raw`, and queues `mailflare-inbound`, `mailflare-outbound`, `mailflare-agent` (see `wrangler.jsonc`).
3. Put the D1 `database_id` in local Wrangler config without committing account-specific IDs.
4. `npm install` then `npm run deploy` (builds with vinext, then `wrangler deploy`).
5. Set the runtime secret: `npx wrangler secret put CF_TOKEN`.
6. Do **not** run remote D1 migrations yourself. Open `/setup` so the empty database is initialized there. Admin → Settings applies later migrations.
7. After setup: add a domain from the same Cloudflare account, create a mailbox, send a test message.

Optional: `DATABASE_URL` / `DATABASE_DRIVER` / object-storage vars must exist before the Worker serves traffic (`docs/databases.md`, `docs/deployment.md`).

Agent paste prompt (also in README): ask for account ID + both tokens, keep Worker name `mailflare`, deploy, then hand the user `/setup`.

## Docker

```bash
git clone https://github.com/hieunc229/mailflare && cd mailflare
cp .env.docker.example .env.docker
# edit receiving/sending settings in .env.docker
docker compose up -d --build
```

Prebuilt image: `docker compose -f docker-compose.image.yml up -d`. Default storage is a local SQLite file under `DATA_DIR`. Full guide: `docs/deploy-docker.md`.

## Vercel

Needs a hosted `DATABASE_URL` (or Turso), private object storage (Vercel Blob **must be private**, or S3/B2), queues (Vercel Queues or QStash), and `CRON_SECRET`. Receiving is via the email relay Worker, Resend, or SES — not Cloudflare Email Routing on the Vercel app itself. After deploy, start the five-minute schedule. Guide: `docs/deploy-vercel.md`.

## After deploy

- Troubleshooting: `docs/troubleshooting.md`
- Providers (send/receive independently per domain): `docs/providers.md`
- MCP endpoint once the app is up: `https://<origin>/mcp` — see skill `mailflare-mcp`
