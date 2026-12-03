---
name: build-stack-right
description: Auto-use, without being asked, whenever building, planning or reviewing ANY app, website, tool or coding project: walk all 14 production layers (frontend to availability, recovery and lean efficiency) so nothing beyond frontend/backend is forgotten.
---

# BuildStackRight

## Auto-use

Apply this skill on your own whenever the request involves building, planning, fixing or reviewing an app, website, tool or any code. The user does not need to name it, and you do not ask permission. Say in one short line that you are following the 14 layers, then work through them quietly.

A real product is not just "frontend + backend". Every coding project gets checked against all 14 layers below. Order is flexible: work them in whatever sequence fits the project, but never finish without having considered each one.

## The 14 layers

| # | Layer | Decide / check |
|---|---|---|
| 1 | Frontend | UI, responsive/mobile, accessibility, loading/empty/error states |
| 2 | APIs & backend logic | Endpoints or server functions, validation of every input, business rules |
| 3 | Database & storage | Schema, migrations, file/image storage, backups of data |
| 4 | Auth & permissions | Sign-in method, roles, who may read/write what |
| 5 | Hosting & deployment | Where it runs (e.g. Vercel, GitHub Pages, Supabase), domain, HTTPS, env vars |
| 6 | Cloud & compute | Serverless vs server, background jobs, cron, cost limits |
| 7 | CI/CD & version control | Git repo, branches, automatic tests/build on push, preview deploys |
| 8 | Security & RLS | Row Level Security on every table, secrets only in env/.env (never in code), headers, dependency audit, GDPR |
| 9 | Rate limiting | Limits on login, forms, APIs and paid AI calls to stop abuse and surprise bills |
| 10 | Caching & CDN | Static assets on a CDN, cache headers, image optimization |
| 11 | Load balancing & scaling | What breaks at 10x users; managed platforms usually cover this |
| 12 | Error tracking & logs | Sentry or similar, readable logs, alerts |
| 13 | Availability & recovery | Backups tested, rollback plan, uptime monitor, what happens if a service is down |
| 14 | Lean & efficient | Fewest tokens and usage limits while building; small code, light pages, little memory, CPU and energy at runtime; reuse before building |

## How to apply

1. At the start, size the project. A single static page needs only a short answer for most layers ("not needed: no user data"). A real app with users, data or payments needs every layer filled in.
2. In the plan (or in blueprint-forge's docs), add a "14 layers" table: each layer -> decision, or "not needed because ...". Never leave one blank.
3. Build in any order. Before saying the project is done, re-check the table and report any layer still open as a risk.
4. Prefer free, open-source and already-connected tools (Supabase, Vercel, Sentry, GitHub). Ask before anything that costs money.

## Helpful skills by layer

- Planning: blueprint-forge, craftsman-protocol, plan-and-do
- 1 Frontend: taste-engine, impeccable, frontend-design, pixel-law
- 3/4/8 Database, auth, RLS: database-skills, database-migrations
- 8 Security: vibesec, security-review, gdpr-data-handling
- 12 Errors: Sentry connector; 5/6 Hosting: Vercel connector
- Testing before done: webapp-testing
