---
name: mailflare-mcp
description: Connect an external AI client to Mailflare's HTTP MCP server at /mcp, create MCP API keys, and use mail/calendar/admin tools safely. Use when wiring Claude, Codex, or another MCP client to Mailflare.
---

# Mailflare MCP

Mailflare exposes a **Streamable HTTP** MCP server on the running app. There is no local `npx` mail server binary — the documented launch is the deployed origin.

Canonical docs: `docs/email-assistant-and-mcp.md`. Bundled client stub: `.mcp.json` (replace `YOUR_MAILFLARE_ORIGIN` and set `MAILFLARE_API_KEY`).

## Connect a client

1. In Mailflare open **Settings → API keys** and create a key with **Allow MCP access**.
2. Choose mailboxes and mail permissions. The secret is shown once.
3. Point the client at:

| Setting | Value |
| --- | --- |
| URL | `https://<your-mailflare-origin>/mcp` |
| Transport | Streamable HTTP |
| Header | `Authorization: Bearer <key>` |

Example `.mcp.json` entry:

```json
{
  "mcpServers": {
    "mailflare": {
      "type": "http",
      "url": "https://mail.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${MAILFLARE_API_KEY}"
      }
    }
  }
}
```

Keys can also be managed at `/api/agent/mcp-keys` while signed in.

## Permissions and tools

### Mail (MCP key scopes)

| Permission | Tools |
| --- | --- |
| Read | `list_mailboxes`, `list_emails`, `search_emails`, `get_email`, `get_thread`, `list_templates`, `get_template`, `get_scheduled_send`, `list_conversation_notes` |
| Draft | `draft_email`, `draft_reply`, `update_draft`, `discard_draft`, `cancel_scheduled_send` (also needs send rights on the mailbox) |
| Organize | `mark_email_read`, `move_email`, `move_emails`, `add_conversation_note`, `update_conversation_note`, `delete_conversation_note` |
| Request send | `request_send`, `get_send_request` |

**Sending is never automatic.** `request_send` creates a review the user confirms in Mailflare. Do not invent a direct-send MCP path.

`list_emails` pages with a cursor: omit `cursor` first, then pass `nextCursor`. A cursor is a message ID; `null` means the end.

### Calendar

Needs **Read calendar** or **Manage calendar**. Tools: `get_calendars`, `get_schedule`, `search_events`, `get_event`, `find_free_time`, `create_event`, `update_events`, `delete_events`. Use ISO 8601 with offsets. Ranges max 90 days. Updates/deletes affect the whole recurring series. No invitations are sent over MCP.

### Admin

Separate key from **Admin → API keys**. Manages domains, accounts, mailboxes, storage — **cannot read mail**. See `docs/api.md`.

## Built-in assistant (optional)

Admin → Agent configures Cloudflare Workers AI or an OpenAI-compatible provider. Auto-drafts stay off until enabled per mailbox; a person reviews every send. Chat-only tools (files, bulk propose, star/snooze, etc.) are documented in `docs/email-assistant-and-mcp.md` and are not the same surface as MCP.

Outside MCP servers added to the assistant need `MCP_ENCRYPTION_KEY` (16+ chars) or tokens are stored in plain text. Migration `0107_mcp_credentials` (PG/MySQL `0031`).

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Key sees no mail | Select the mailbox and permissions on the key |
| Cannot send | Confirm the review link in Mailflare (by design) |
| `/mcp` 401 | Missing/invalid Bearer key, or host mismatch |
| Chat empty | Set a provider under Admin → Agent |
