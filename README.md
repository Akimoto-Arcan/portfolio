# Chris Carpenter — Software Portfolio

Full-stack developer (North Carolina, remote-friendly). I ship products people use every
day: a production ERP/CMMS that runs an entire manufacturing facility, an AI automotive-repair
platform live on the public internet, a reusable PHP application framework, and a spread of
backend, mobile, and infrastructure projects.

- **GitHub:** https://github.com/Akimoto-Arcan
- **LinkedIn:** https://linkedin.com/in/chris-carpenter-dev
- **Live product:** https://arcan-cars.com (Arcan)
- **Core stack:** PHP · TypeScript/Next.js · Python/FastAPI · MySQL/MariaDB · Kotlin · Docker
- **Breadth:** 15 repositories · ~300 commits · 10 languages in production code

---

## Headline accomplishments (resume-ready)

- **Solo-designed, built, and operate a production ERP + CMMS** running a live manufacturing
  facility end to end — inventory, maintenance, quality assurance, lab data, work orders,
  attendance, analytics, real-time chat, and native mobile apps. ~3.5M lines of PHP plus a
  modern JS/CSS front end, deployed on a self-hosted LAMP stack with staging/production
  environments and a documented phased-migration and build system.
- **Designed and shipped Arcan (arcan-cars.com), an AI automotive-repair assistant**, to public
  users: Next.js 16 + TypeScript front end, a Python/FastAPI RAG knowledge service over
  ChromaDB, local-LLM inference via Ollama with a 40+ model cloud fallback router, Stripe
  token-metered billing, and HTTPS delivery through a Cloudflare Tunnel. 76 commits.
- **Authored PhoenixPHP**, an open-source, installer-driven PHP framework (Auth, RBAC,
  multi-DB, REST, multi-layer caching, CSRF/security hardening) with 7 plug-and-play business
  modules (POS, CMMS, Inventory, Production, Chat, Scheduling, Reporting) — the distilled,
  reusable core of the ERP work above.
- **Built an on-prem Retrieval-Augmented-Generation system** that answers questions over
  internal manufacturing data with no external dependencies — FastAPI + Qdrant vector search +
  Ollama, with incremental DB-change re-indexing. Fully offline, no rate limits, no paywalls.
- **Delivered multiple self-hosted infrastructure systems**: a Frigate-based IP-camera NVR with
  ONVIF auto-discovery, role-based access, and SSO; a mobile-first maintenance ticketing app;
  and an Android HUD launcher with an integrated AI voice assistant.
- **Language range in shipped code:** PHP, TypeScript, JavaScript, Python, Kotlin, SQL, Lua,
  C++, Bash, Dockerfile.

---

## Flagship: FMS Enterprise Production System (private)

A self-built ERP/CMMS platform that runs a real manufacturing operation. Spread across three
repositories representing its development lifecycle — `fms-development` (37 commits),
`fms-core` (29 commits, "core files"), and `fms-production` (91 commits, the live system).

**What it does**
- Inventory and parts management, asset tracking, and work-order lifecycle
- Preventive-maintenance scheduling and CMMS workflows
- Quality Assurance / ISO document control and audit tooling
- Lab and production data capture, defect logging, analytics dashboards
- Attendance, scheduling, and activity/audit logging
- Real-time facility chat (channels, presence, mentions, moderation, bans)
- Admin panel with granular access control
- Native/mobile companion apps (packaged Android APK) and a mobile PWA

**Engineering depth**
- ~3.5M lines of PHP with a modern JavaScript/CSS front end
- Documented phased migration (Phase 3 migration report), a dedicated build system,
  performance and error-handling guides, CSRF hardening, and deployment checklists
- Separate `.env` staging/production configuration and a self-hosted LAMP deployment
- Linting/formatting toolchain (ESLint, Prettier, Stylelint) committed to the repo

**Stack:** PHP · JavaScript · MySQL/MariaDB · HTML/CSS · Shell · PowerShell · Android

---

## Featured public projects

### Arcan — AI Automotive Repair Assistant  · `TypeScript` · 76 commits · [arcan-cars.com](https://arcan-cars.com)
An AI "mechanic that actually knows cars" — vehicle-specific diagnostics with wire colors, pin
numbers, torque specs, and step-by-step procedures, not generic chatbot answers.
- AI chat scoped to 500+ vehicle models across 40+ makes (1980–2026)
- Interactive wiring diagrams: 33 circuit types, click-to-trace, click-to-diagnose, photo
  upload with AI vision analysis
- OBD2 Bluetooth scanner over the Web Bluetooth API — 12 live data gauges, DTC read/clear
- RAG answers from indexed YouTube transcripts and automotive reference sites
- Anthropic-style credit billing: per-model input/output token pricing, usage dashboards, Stripe
- Admin dashboard: revenue, request volume, model usage, user management
- **Architecture:** Next.js 16 (App Router) + Tailwind v4 + Vercel AI SDK v6 → Python FastAPI
  knowledge API (ChromaDB + sentence-transformers) → Ollama local LLM; Auth.js v5 + Prisma/SQLite;
  Cloudflare Tunnel for HTTPS.

### PhoenixPHP — ERP/CMMS Application Framework  · `PHP` · 17 commits
A plug-and-play PHP framework for ERP, CMMS, POS, and internal business tools. Clone, run the
7-step web installer, and get a working app with auth and RBAC.
- **Core:** session auth with brute-force lockout and device whitelisting; RBAC with 8 roles,
  23 permissions, and permission inheritance; segment-based router with middleware; template
  view engine; settings store; multi-layer cache (Redis → APCu → file); CSRF, validation, rate
  limiting, security headers; light/dark theming.
- **Modules (self-registering):** POS (10 tables / 28 endpoints), CMMS, Inventory, Production
  (lines, runs, downtime, OEE), Chat, Scheduling, Reporting (builder + PDF/CSV export).
- PSR-4 `Phoenix\` namespace, mysqli + PDO connection pooling, factory-based payment gateways.

### FloorAlert — Maintenance Ticketing System  · `JavaScript` · 16 commits
Mobile-first incident reporting and work-order system for industrial facilities.
- 5-tap / 30-second incident reports with QR asset scanning, photo/voice notes, offline queueing
- Multi-channel notifications (FCM push, Twilio SMS, email) with role/severity/location routing
- Full work-order lifecycle, labor-time tracking, assignment modes, parts logging
- Hierarchical asset registry (Site → Area → Line → Asset → Sub-asset) with printable QR codes
- Preventive-maintenance scheduling; dashboards for MTTR, MTBF, backlog, first-time-fix rate

### IP Camera System — Self-Hosted NVR  · `Python/HTML` · 5 commits
A complete surveillance platform turning any RTSP camera network into a centralized system.
- Live multi-camera grid, 24/7 Frigate recording, DVR-style instant playback, motion timeline
- ONVIF auto-discovery and one-click camera time sync
- Role-based camera access, HMAC-signed SSO tokens, stall detection with auto-reconnect, clip export
- **Stack:** Docker Compose · Nginx reverse proxy · Flask dashboard/API · Frigate NVR · go2rtc (WebRTC/MSE)

### A.E.G.I.S. Launcher — Android HUD + AI Voice Assistant  · `Kotlin` · 19 commits
A sci-fi HUD home-screen launcher with an animated arc reactor, up to 16 draggable orbiting app
icons, live widgets, and a built-in voice assistant (wake word "Aegis", 8 neural TTS voices via
Edge TTS, LLM responses via OpenRouter). Kotlin + Jetpack Compose, Hilt, Retrofit/Moshi,
Coroutines/Flow, Canvas rendering. Android 12+.

### fms-ai — On-Prem RAG Backend  · `Python` · 4 commits
Local Retrieval-Augmented-Generation over internal FMS data — no internet, no rate limits.
FastAPI app (modular: retriever / llm / documents), Qdrant vector store, Ollama inference, and a
DB watcher that polls MySQL and re-indexes incrementally. Ingests PDF/DOCX/PPTX/XLSX.

### devpath — Interactive Learning Platform  · `Python/CSS` · 2 commits
Self-hosted platform with 35 intermediate lessons across 7 languages (Python, PHP, JS, SQL, Lua,
C++, Bash) — concept + working example + exercise + hint/solution. FastAPI + SQLite backend,
file-based markdown lessons, Prism.js highlighting, progress tracking, dark theme.

### onboard-api — Data Onboarding Validation API  · `Python` · FastAPI
A CSV customer-data validation service that returns row-level, field-by-field error reports
before data reaches production. Job-based REST API with auto-generated OpenAPI/Swagger docs —
built to model the data-validation work of a Technical Support / Implementation Engineer.

---

## Additional repositories

| Repo | Lang | What it is |
|------|------|-----------|
| `fms-production` / `fms-core` / `fms-development` | PHP/JS | The three-stage FMS ERP/CMMS lifecycle (flagship, above) |
| `AI-Agency` | — | AI automation agency assets: document digitization, outreach, client agreements |
| `dars-raid-bot` | Python | FFXIV raid coordination bot |
| `fallout` | Lua | Early scripting project (account's first repo, 2019) |
| `Akimoto-Arcan` | Markdown | GitHub profile README |

---

## Technical profile

**Languages:** PHP, TypeScript, JavaScript, Python, Kotlin, SQL, Lua, C++, Bash
**Frontend:** Next.js (App Router), React, Tailwind CSS, Vercel AI SDK, Jetpack Compose
**Backend:** FastAPI, Flask, custom PHP MVC (PhoenixPHP), REST API design, OpenAPI
**Data/AI:** MySQL/MariaDB, SQLite, Prisma, ChromaDB, Qdrant, RAG pipelines, Ollama local LLMs,
sentence-transformers, OpenRouter multi-model routing
**Infra/DevOps:** Docker & Docker Compose, Nginx, Cloudflare Tunnel, self-hosted LAMP, systemd,
staging/production environments, Frigate/go2rtc, ONVIF
**Security:** session auth, RBAC, CSRF protection, brute-force lockout, rate limiting, HMAC SSO,
security headers
**Billing/Payments:** Stripe, token-metered usage accounting

**What the work demonstrates:** I own systems end to end — architecture, backend, front end,
database, deployment, and operations — and I run them in production for real users, not as
demos. I reduce repeated problems into reusable platforms (ERP work → PhoenixPHP) and I pair
pragmatic self-hosting with modern AI tooling.
