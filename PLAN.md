---
status: active
phase: "design"
domain: work
tw_project: work.moana
created: 2026-12-02
---

# Plan — moana

Private collaboration space for Ohana, its team and clients: message board, to-dos, docs and files, schedule, check-ins. Cloudflare Workers + D1 + R2 behind Access; git-published docs update on push.

## Goal

A gated, collaborative space where Nextern, the Serbia team and US people get Ohana's research and decks (always current from git) plus a message board, to-dos, schedule and check-ins, in one place.

## Phases

1. **Skeleton:** Worker + D1 + R2, Access in front, identity from the Access JWT, project list scoped per user, deploy on push
2. **Core:** message board with comments, to-dos, file uploads
3. **Docs:** publish git docs/decks into projects (sources: creative repo, research folders)
4. **Schedule and check-ins:** milestone view; Cron-driven check-ins
5. **Agent API:** endpoints/MCP for posting, to-dos, check-in summaries, with limits and an action record
6. **Cutover:** move Nextern from nextern.ohana-tech.com

## Open Questions

- Hostname (e.g. moana.ohana-tech.com, or a client-neutral name for client-facing use)
- Access login methods per audience: email one-time code, Microsoft (Nextern), Google
- Email provider for check-in delivery
- Notifications: email digests for new posts and assignments?
- How git docs are pulled in: same repo, a build step across repos, or a publish step from each source repo
- Framework: plain Workers + HTMX vs. a small framework (Hono, etc.)
- Name: "Moana" is also a Disney film title; fine internally, check before using it as a client-facing brand
