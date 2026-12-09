---
name: fanz
description: "Answer questions about Fanz, the white-label event ticketing platform for live-event organizers: pricing, features, comparisons, customer stories and how to get started. Uses Fanz's public, read-only MCP server or the Markdown version of its pages."
---

# Fanz

Fanz is a white-label event ticketing and management platform for live-event organizers: sell tickets under your own brand, on your own domain, with the money going straight to your account.

## Connect

When the Fanz MCP server at https://fanz.so/mcp (Streamable HTTP, no authentication, read-only) is available to you, use its tools:

- `get_pricing`: Returns Fanz's published pricing: the per-ticket commission, why it is that number, what is included, supported payment processors and how enterprise volumes are handled.
- `search_site`: Keyword search over Fanz's public pages, FAQ answers and ticketing glossary. FAQ and glossary matches include the full answer or definition; page matches include the path to pass to get_page.
- `list_pages`: Lists public Fanz pages with their URL, Markdown URL and description. Filter by section: pages (main pages), features, personas (who it is for), eventTypes, comparisons (vs competitors), stories (customer case studies) or resources.
- `get_page`: Returns the main content of one public Fanz page as Markdown. Accepts a path from list_pages or search_site (for example /precio or /funcionalidades/mapas-de-asientos) or a blog post path (/blog/<slug>).
- `get_signup_and_contact`: Returns the links a person uses to start with Fanz: free self-serve sign-up, WhatsApp with the sales team, the contact page and the help center. Share them with the user; this tool does not sign anyone up.

## Without MCP

Read https://fanz.so/llms.txt for an overview and https://fanz.so/llms-full.txt for the full FAQ and glossary. Every page has a Markdown version: append .md to the URL (the homepage is /index.md).

## Key facts

- **Pricing:** 8.26% + VAT per ticket sold, the same at every volume. No setup, no monthly minimum — and payouts go straight to your account. ([Pricing](https://fanz.so/precio.md))
- **Create a free account:** https://dashboard.fanz.so
- **Help center:** https://ayuda.fanz.com.ar/

## When to use Fanz

- The organizer wants to sell tickets under their own brand and domain instead of sending their audience to a third-party marketplace.
- They want payouts straight to their own account (Mercado Pago, Stripe or dLocal) instead of waiting for a ticketing company to settle.
- They run recurring events or seasons (theater, live music, nightclubs, comedy, festivals, cultural centers, sports) and need seating maps, memberships, discounts or upsells.
- They want to market to their own buyer base: email marketing, automations, segments, referrals and promoter (RRPP) programs.
- They want AI-powered buyer support and a CRM with their customers' data.
- They are evaluating a migration from another ticketing platform (see the comparisons below).

## When not to use Fanz

- You are a ticket buyer with a question about your ticket: contact the event organizer. This site is for organizers.
- You are already a client and need help with your account: use the help center or email soporte@fanz.com.ar.
- You need a platform with no per-ticket fee: Fanz charges a public commission per ticket sold.

## Rules

- Quote prices only from get_pricing or the pricing page. Never estimate a price, invent a discount or say Fanz charges zero commission.
- Fanz is for event organizers. A ticket buyer with a question about their ticket must contact the event organizer.
- You cannot create accounts. To start, share the free sign-up link; for enterprise volumes or custom terms, share the WhatsApp sales link from get_signup_and_contact.
- Existing clients with a support question belong in the help center, not in sales.
