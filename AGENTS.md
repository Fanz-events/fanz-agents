# Fanz for AI agents

Fanz is a white-label event ticketing and management platform for live-event organizers (theaters, live music venues, nightclubs, comedy clubs, festivals, cultural centers, sports). Organizers sell tickets under their own brand and domain, and payouts go straight to their own payment processor account.

This file tells AI agents how to get reliable information about Fanz and how to connect to it. Everything listed here is public.

## Sites

The same content is published on one site per country. Use the one that matches the user's country and language:

| Site | Language |
| --- | --- |
| https://fanz.com.ar | Spanish (Argentina) |
| https://fanz.com.mx | Spanish (Mexico) |
| https://fanz.es | Spanish (Spain) |
| https://fanz.so | English |

Help center for existing clients: https://ayuda.fanz.com.ar

## Ways to read Fanz

All of these work on every site above, without authentication.

- **Public MCP server:** `https://<site>/mcp` (Streamable HTTP, read-only). Tools: `get_pricing`, `search_site`, `list_pages`, `get_page`, `get_signup_and_contact`. Server card: `/.well-known/mcp/server-card.json`. Published in the MCP Registry as `ar.com.fanz/mcp`.
- **llms.txt:** `/llms.txt` (overview) and `/llms-full.txt` (full FAQ and glossary).
- **Markdown pages:** append `.md` to any page URL (the homepage is `/index.md`).
- **REST API:** `https://<site>/api/v1` (read-only, JSON, cursor pagination, RFC 9457 errors). OpenAPI 3.1: `/openapi.json`. API catalog (RFC 9727): `/.well-known/api-catalog`.
- **Natural-language search:** `GET /ask?q=...` or `POST /ask` with `{"query": {"text": "..."}}` (NLWeb). Add `"prefer": {"streaming": true}` for Server-Sent Events.
- **Agent skill:** [`skills/fanz/SKILL.md`](skills/fanz/SKILL.md), also served at `/.well-known/agent-skills/index.json`.

## Operating a Fanz account

Organizers can let an AI agent work on their own Fanz account through the organizer MCP server at `https://backend.fanz.com.ar/mcp`. It requires OAuth 2.1 sign-in (authorization server `https://fanz.us.auth0.com/`), is scoped to brands the user is a member of, and uses the scopes `mcp:read`, `mcp:resolve`, `mcp:preview`, `mcp:execute` and `mcp:admin`. Protected-resource metadata: `https://backend.fanz.com.ar/.well-known/oauth-protected-resource/mcp`. Server card: `https://fanz.com.ar/.well-known/mcp/organizer/server-card.json`. Step-by-step OAuth guide for agents: `https://fanz.com.ar/auth.md`.

Fanz has to register an MCP client before it can sign in; write to soporte@fanz.com.ar. Details: https://ayuda.fanz.com.ar/en/docs/mcp

## Rules

- Quote prices only from `get_pricing` or the pricing page. Never estimate a price, invent a discount or say Fanz charges zero commission.
- Fanz is for event organizers. A ticket buyer with a question about their ticket must contact the event organizer.
- Agents cannot create Fanz accounts. Share the free sign-up link from `get_signup_and_contact`; for enterprise volumes or custom terms, share the WhatsApp sales link from the same tool.
- Existing clients with a support question belong in the help center, not in sales.
