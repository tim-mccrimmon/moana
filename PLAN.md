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
2. **Core:** message board with comments, to-dos, file uploads, "What's new" view
3. **Docs:** publish git docs/decks into projects (sources: creative repo, research folders)
4. **Schedule and check-ins:** milestone view; Cron-driven check-ins
5. **Agent API:** endpoints/MCP for posting, to-dos, check-in summaries, with limits and an action record
6. **Cutover:** move Nextern from nextern.ohana-tech.com

## Open Questions

- ~~Hostname~~ — decided 2026-12-02: moana.ohana-tech.com
- ~~Access login methods~~ — decided 2026-12-02: email one-time PIN for all audiences for now; Microsoft Entra for Nextern possible later
- ~~Email provider for check-in delivery~~ — decided 2026-12-02: none in v1; check-ins are in-app only, Tim nudges people through Nextern email
- ~~Notifications~~ — decided 2026-12-02: no email in v1; per-user "What's new" view (since last visit) plus unread counts per project, built in Phase 2
- ~~How git docs are pulled in~~ — decided 2026-12-02: moana CI pulls from source repos (all on GitHub) per a manifest in moana (repo, folder, excludes, target project); read-only token; delay until next rebuild is acceptable
- ~~Framework~~ — decided 2026-12-02: Hono + server-rendered JSX + HTMX; git docs rendered to HTML in CI and stored in R2, served by the Worker after a membership check (not Workers static assets, which bypass the Worker by default)
- ~~Name~~ — decided 2026-12-02: stay with moana for now; revisit (trademark check or rename) if it is ever productized or offered beyond a private tool
