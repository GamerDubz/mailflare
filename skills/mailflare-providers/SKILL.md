---
name: mailflare-providers
description: Configure per-domain Mailflare sending and receiving providers (Cloudflare, Resend, Amazon SES), DNS/MX ownership, and cleanup. Use when setting up domains, MX conflicts, Resend webhooks, or SES receiving.
---

# Mailflare sending and receiving providers

Canonical docs: `docs/providers.md`, plus `docs/provider-cloudflare.md`, `docs/provider-resend.md`, `docs/provider-ses.md`.

## Model

On each domain, **sending** and **receiving** are independent columns:

- `domains.sending_provider`: `none | cloudflare | resend | ses`
- `domains.receiving_provider`: `none | cloudflare | resend | ses` (default `cloudflare`)

DNS stays on Cloudflare either way when Mailflare manages the zone (`CF_TOKEN` still required). Switching the selected provider does **not** change DNS by itself — each provider's **Setup** does. **Clean up** removes config for an unselected provider.

Outbound path: `sendThroughProvider` after `getOutboundProviderConfig` resolves the From domain (`none` throws). Inbound non-Cloudflare: `intakeProviderMail` → same intake pipeline; reject/forward rules differ (reject drops; domain forward unavailable).

## Admin UI flow

1. **Admin → Domains** → expand the domain.
2. Under receiving or sending, enable a provider card and enter credentials.
3. Press **Setup** and wait for the green check (amber = incomplete).
4. Only one service may own apex MX. `publishMx` returns HTTP 409 `MX_CONFLICT` if other MX exist; confirm and retry with `replaceMx`.

Cloudflare Worker email routes (`ensureMailboxDomainRouting`) exist only when receiving is `cloudflare`.

## Cloudflare

- Receiving: Email Routing rules targeting worker name `CF_EMAIL_WORKER_NAME` (must match deployed Worker `name`, default `mailflare`).
- Sending: Email Sending binding; 5 MiB message budget with link fallback for large attachments.

## Resend

- One API key: `RESEND_API_KEY` or `app_settings.resend_api_key`.
- One Resend domain per hostname for both capabilities; cleanup disables only the unused half when the other still uses Resend.
- Inbound: `/api/inbound/resend` verifies Svix (`app_settings.resend_webhook_secret`) then downloads raw MIME.
- Provider events: `/api/provider-events/resend` for bounces/complaints → suppression list (`docs/deliverability.md`).

## Amazon SES

- Credentials: `AWS_*` env or `app_settings.aws_config`; validated with STS then SES/SNS/S3 probes.
- Sending: SESv2. Receiving: SES receipt rules → S3 → SNS HTTPS to `/api/inbound/ses` (token in URL). Needs a region in `SES_RECEIVING_REGIONS` and public HTTPS `APP_URL`.
- Apex MX matching `inbound-smtp.*.amazonaws.com` is receiving; other SES DNS is typically sending.

## Differences that bite

| Topic | Resend / SES vs Cloudflare |
| --- | --- |
| Domain `forward` routing rules | Not available after accept |
| `reject` rules | Drop the message |
| Large outbound attachments | Attached directly (link fallback above ~20 MB) |
| Incoming oversize | Dropped (~25 MiB) |

## Related

- Suppression mode `off` / `record` / `enforce`: `docs/deliverability.md`
- DMARC / TLS-RPT report address `mailflare-reports@`: `docs/dmarc-reports.md`, `docs/mta-sts.md`
- Public API domain fields `receivingProvider` / `sendingProvider`: `docs/api.md`
