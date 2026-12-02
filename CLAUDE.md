---
project: moana
domain: work
---

# moana

Private collaboration space for Ohana, its team and clients: message board, to-dos, docs and files, schedule, check-ins. Cloudflare Workers + D1 + R2 behind Access; git-published docs update on push.

A self-built "Basecamp-lite." Basecamp itself can't be self-hosted, and 37signals' open-source apps (Campfire, Fizzy, Writebook) cover only parts of the need, so Ohana builds and runs its own.

## Audiences

- Nextern (client): research, decks, discussion, shared to-dos
- Ohana team in Serbia and US: tasks, check-ins, internal docs
- Each audience sees only its own projects

## Features (v1)

| Feature | Notes |
|---|---|
| Message board | Posts with threaded comments |
| To-dos | Lists, assignee, due date, done; no Gantt, no custom fields |
| Docs and files | R2 uploads, plus git-published docs/decks rendered in the same project |
| Schedule | Milestones; to-dos with due dates appear on the same view |
| Check-ins | Recurring questions via Cron Trigger; answers collected into a project feed |

**Out of scope:** chat (Signal covers internal chat, decided 2026-09-14).

## Tech Stack

- Cloudflare Workers (app), D1 (structured data), R2 (files and rendered git docs)
- Hono with server-rendered JSX + HTMX; static assets only for CSS/JS
- Cloudflare Access controls who can reach moana at all (email one-time PIN for now); the Worker verifies the `Cf-Access-Jwt-Assertion` header itself
- Per-project visibility is enforced in the app: a D1 membership table (email → project) checked on every request; no passwords or user accounts of our own
- Hosted at moana.ohana-tech.com
- Deploy on push to main (Cloudflare git build or GitHub Action), not manual `wrangler deploy`

## Architecture

Two kinds of content:

1. **Git content** (app code, docs, research, decks): changes by commit; deploys on push.
2. **App content** (posts, comments, to-dos, uploads, check-in answers): lives in D1/R2; changes live when people use the app.

Planned: a small API (and possibly MCP server) so agents can post announcements, create to-dos, and summarize check-ins. Agent actions need clear limits and a record of what was done (dogfood case for SCS/SCP).

## Key Decisions

- 2026-12-02: build on Cloudflare rather than adopt Monday/ClickUp/Basecamp or self-host the 37signals apps on the homelab (client-facing uptime, git-backed docs)
- 2026-12-02: subdomain of ohana-tech.com; may replace nextern.ohana-tech.com over time
