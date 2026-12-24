# Igor Kim — Senior Frontend Engineer

**Stack:** TypeScript, React 19, Next.js, Vue.js, Nuxt, Electron, Node.js
**Niches:** real-time chat, virtualized lists, FinTech / crypto exchange UIs, AI-driven tooling
**Location:** Astana, Kazakhstan · UTC+5 (MSK+2) · remote
**Email:** homeronkis@gmail.com
**LinkedIn:** https://www.linkedin.com/in/igor-kim-45a3b817a/
**Live CV:** https://homeronkis.github.io/CV_homeronkis/
**GitHub:** https://github.com/homeronkis

---

## Summary

Senior Frontend Engineer, 8 years in production. My specialty is interfaces where something
heavy happens on the client in real time: chat under load, exchange order books, media.

Most of that time has been chat and finance. For the last four and a half years I've owned
the chat module of a corporate communications client with video calling — 10k+ message
threads virtualized, detached chat windows over Electron IPC, batched read-receipts. Before
that I built a Matrix-protocol chat product from zero at Bastyon (formerly Pocketnet), solo
for six months and then leading one full-time engineer, with Olm/Megolm end-to-end encryption
and device cross-signing. Earlier: crypto exchanges in Amsterdam, where a real-time order
book over WebSocket and multi-step AML/KYC flows held conversion as the team's primary KPI.

On most of these I was the sole frontend or the chat lead. I work best as the person who
owns the client side end to end.

Alongside work I run Heiks, a personal production dashboard on React 19 / Vite / FastAPI —
my first full-stack system built from scratch: 46 pluggable apps, a built-in MCP server with
32 tools an AI agent drives the same way a person does, and a multi-provider LLM fallback
chain. 1000+ backend tests, an 81-check Playwright e2e suite, CI.
Live projects: https://duty.heiks.uk, https://f2b.heiks.uk, https://kids.heiks.uk

---

## Skills

**Languages:** TypeScript (daily), JavaScript (ES6+), HTML5, CSS3, Python (FastAPI / pydantic for tooling).

**Frameworks:** React 19 (concurrent, Suspense, hooks-deep), Next.js, Vue 2/3, Nuxt, Electron.

**State management:** Redux Toolkit, MobX-State-Tree, Zustand, TanStack Query (React Query), Vuex.

**Real-time / messaging:** WebSockets, WebRTC, Matrix JS SDK + Synapse, Olm/Megolm encryption, virtualized lists (react-window, react-virtualized, custom), Intersection Observer flows, OpenGraph link previews, paste-from-clipboard attachment pipelines.

**Cross-platform:** Electron (multi-window IPC, native menus, file system integration, system tray), PWA (service workers, Web Push VAPID, offline cache, manifest icons, iOS standalone).

**Styling / motion:** Tailwind, SCSS / Less, styled-components, emotion, Framer Motion, CSS variables for theming.

**Testing / build:** Jest, React Testing Library, Vitest, Playwright, Vite, Webpack, Babel, Docker Compose, GitHub Actions.

**Networking / data:** REST, GraphQL (consumer), Axios / Fetch, REST cache strategies, retry/backoff patterns, network-aware loading.

**Adjacent (personal project, not commercial):** Node.js, FastAPI / Python, Docker, basic blockchain & E2E encryption.

**AI tooling:** built and run an MCP server (32 tools over JSON-RPC 2.0, driven from Claude Desktop / Cursor), multi-provider LLM fallback chains with graceful degradation and subprocess context isolation, prompt design for ranking and generation pipelines.

**Methodology:** Scrum, Agile, async-friendly remote teams.

**Languages (human):** Russian (native), English (technical: reading, writing, async chat).

---

## Experience

### Redux Externals — Mar 2022 to present · 4 y 8 m

**Senior Frontend Engineer · Remote.**

**Stack:** React, Redux Toolkit, TypeScript, Electron, WebSocket, WebRTC, TanStack Virtual, Jest, Playwright, MongoDB.

Corporate communications client with video calling. I own the chat module in the desktop
and web versions. Client and product are under NDA.

- Rebuilt the channel thread list on TanStack Virtual: scroll jumps fell from up to 440 px to under 0.4 px, validated on test channels of up to 5,000 threads.
- Made WebRTC meetings resilient in the iOS installed web app (PWA): microphone recovery after device lock, reconnection after background suspension closes the sockets.
- Virtualized message lists: 10k+ messages per thread, opening scrolled straight to the bottom and staying smooth on low-end machines (react-window + Intersection Observer).
- Detached chat windows over Electron IPC: open any thread in a separate window, drag it across monitors, and state stays in sync across all of them.
- Attachment pipeline: upload with progress, paste-from-clipboard, image preview, exponential-backoff retry on flaky network.
- Read-receipt batching with an Intersection Observer. A message marks as read only when it's actually on screen, and reads are batched into one server call per second instead of one per message.
- Custom context menus on attachments and messages, keyboard shortcuts, polished hover/focus states.
- Write and maintain tests within a regression suite of about 4,000 Jest tests; validate changes across Chromium, Firefox, Electron and iOS with Playwright and on real devices.
- Assessed 129 open frontend issues for release readiness, identified the production blockers and set the fix order.

### Bastyon (formerly Pocketnet) — Sep 2020 to Nov 2021 · 1 y 3 m

**Frontend Engineer, chat lead · Remote.**

**Stack:** Vue.js, Matrix JS SDK, Synapse, Olm/Megolm E2E encryption, Docker.

- Built the entire chat product on Matrix protocol from zero. Solo for the first 6 months, then led one full-time engineer for the remaining 9 months.
- Roughly 60% of the Matrix JS SDK surface used; the integration layer is reusable as a library on any future Matrix-based project.
- Direct and group chats, contact management with search across thousands of users, invites, group admin (members, files, images, rename, mute, kick).
- Message types: text, images with inline preview, files with progress / download / preview, URL link previews via OpenGraph, image gallery, reply threads.
- End-to-end encryption: Olm / Megolm key verification, device cross-signing, encrypted attachments.
- Single codebase serves desktop, tablet, mobile.
- Live: https://pocketnet.app/index

### Earlier experience — 2018 to 2021

- **NEO DOC** · Jul 2021 to Oct 2021 · Frontend Engineer, tech lead of the MVP · Bishkek. Booking service: calendar with slot availability, order forms. Vue.
- **AZARA** · Jul 2020 to Apr 2021 · Frontend Engineer · Amsterdam, remote. Crypto exchange front-end with a real-time order book over WebSocket. Vue, Nuxt.
- **BoxExchanger** · Mar 2019 to Aug 2020 · Frontend Engineer, sole frontend · Amsterdam, remote. Exchange product: marketing site, trading demo and admin panel from scratch. Vue, Nuxt.
- **OptDyn / Subutai** · Jun 2018 to Jul 2019 · Frontend Engineer · Delaware, remote. Peer-to-peer cloud platform: marketplace and container backup interfaces, PGP key generation in a browser extension, a Three.js network globe. AngularJS.

---

## Personal projects

### Heiks — personal production AI dashboard · 2024 to present

**Solo engineer**

My first full-stack system built from scratch — backend, frontend and infrastructure.

**Stack:** React 19, TypeScript, Vite, TanStack Query, Framer Motion, FastAPI, Pydantic, Playwright, Vitest, Cloudflare Tunnel.

- Pluggable apps architecture, 46 apps at last count: each feature is a self-contained `apps/{slug}/` container whose manifest.json declares three surfaces (UI, REST API, MCP-callable tools), its data scope, and a whitelist of permissions. Adding a feature is dropping a folder; no core wiring.
- Built-in MCP server: 32 tools across 15 apps served from one JSON-RPC 2.0 endpoint. Claude Desktop or Cursor read and write real dashboard data; the endpoint is owner-gated.
- Multi-provider LLM reliability layer: an ordered fallback chain (Claude CLI, then GLM via z.ai, then local Ollama) with graceful degradation, plus subprocess context isolation so coding-session instructions can never bleed into app generations. Jobs/news scoring runs a regex pre-filter, then an LLM ranks candidates against a structured-JSON contract.
- Fail-closed authorization: a single middleware gates every `/api/*` route off a Cloudflare Access-verified identity, so a new route cannot accidentally ship public. A separate demo host curates an app allowlist, opens only an explicit list of AI generations (no deletes or resets), gives each visitor a copy-on-write data bucket, forces free LLM backends and rate-limits per IP.
- VAPID Web Push + service worker with offline cache and background pipeline-completion notifier. Diagnosed and shipped a fix for a pywebpush 2.x ↔ py_vapid PEM-vs-DER mismatch in production.
- Cloudflare Tunnel + Cloudflare Access (Google OAuth) for zero-port-forward delivery on a residential connection.
- Test discipline: 1000+ backend tests running in ~15s, 63 Vitest unit tests, an 81-check Playwright e2e smoke, CI with lint + typecheck + build + tests. Every bugfix lands test-first. Lazy chunks for non-landing pages cut initial bundle ~30%.

### Duty Engineer — interactive simulator of a backend on-call shift · 2026

**Solo engineer · Live: https://duty.heiks.uk**

**Stack:** TypeScript, PixiJS, Vite, Pyodide, Vitest, Node.js.

- Scenarios on database replication, caching, queues, connection pools and failover, with Go and Python exercises that run in the browser.
- Accounts and progress sync through a dependency-free Node.js API; 450+ automated tests.

### Front2Back — full-stack learning platform · 2026

**Solo engineer · Live: https://f2b.heiks.uk**

**Stack:** React 19, TypeScript, CodeMirror, FastAPI, PostgreSQL, Docker.

- In-browser code editor, automated exercise checks, audio lessons and saved progress.

### Tykovka — offline-first web app with games and stories for toddlers · 2026

**Solo engineer · Live: https://kids.heiks.uk (in Russian)**

**Stack:** JavaScript, PWA, Service Worker, Playwright.

- 60+ mini-games, cartoons and narrated stories; works offline and installs to the home screen, with no ads or sign-up.
- Automated tests play the games from start to finish across difficulty levels.

---

## Focus areas

- **Real-time chat at scale.** Matrix JS SDK (~60% surface used in production), Olm / Megolm E2E encryption, WebSockets, virtualized 10k+ message threads via react-window + Intersection Observer, paste-from-clipboard attachments, batched read-receipts.
- **Crypto and FinTech UIs.** Exchange forms, real-time order books over WebSocket, multi-step AML/KYC flows that hold conversion KPI as the team's primary metric.
- **Performance work.** React render profiling, bundle splitting (lazy chunks for non-landing pages, ~30% initial-bundle cut on my dashboard), intersection-observer lazy loading, network-aware caching, virtualization where the data is real-world large.
- **AI-aware frontends.** Plugin architectures where each feature exposes a UI, a REST API, and MCP-callable tools, so a Claude or GPT agent can act on the same surfaces a person uses. I keep the LLM side pragmatic: it runs over a subprocess against a structured-JSON contract, with a fallback pool for when it's down.

---

## Contact

**Email:** homeronkis@gmail.com
**LinkedIn:** https://www.linkedin.com/in/igor-kim-45a3b817a/
**Live CV (rendered):** https://homeronkis.github.io/CV_homeronkis/
**GitHub:** https://github.com/homeronkis
**Location:** Astana, Kazakhstan (UTC+5)

Available: remote, full-time, UTC+5 (MSK+2).
Kyrgyz citizen (EAEU member state) — no work permit required for employment in Russia.
