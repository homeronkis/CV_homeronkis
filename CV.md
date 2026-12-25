# Igor Kim — Senior Frontend Engineer

React · TypeScript · Electron · AI-agent-assisted development

**Location:** Astana, Kazakhstan · UTC+5 · remote
**Email:** homeronkis@gmail.com · **Telegram:** @way1ks
**LinkedIn:** https://www.linkedin.com/in/igor-kim-45a3b817a/ · **GitHub:** https://github.com/homeronkis
**Live CV:** https://homeronkis.github.io/CV_homeronkis/ · Russian: https://homeronkis.github.io/CV_homeronkis/?lang=ru

Open to remote, full-time or contract. Kyrgyz citizen (EAEU) — no work permit required in Russia.

## Summary

Senior frontend engineer with **8 years** in production, building complex real-time interfaces: **chat, video calls, exchange order books**. For four and a half years I have owned the chat module of a corporate communications client with video calling (web and Electron). I work with **AI coding agents** every day and built my own MCP server with 32 tools for them.

## AI in development

- Claude Code in daily work: I run tasks through several agent sessions, review the generated code myself and cover it with tests.
- MCP server with 32 tools for AI agents in my own project Heiks: 46 pluggable apps, 1,000+ backend tests, Playwright e2e.

## Skills

- **Core:** React, TypeScript, Redux Toolkit, Electron, WebSocket, WebRTC
- **Performance & chat:** TanStack Virtual, react-window, Matrix JS SDK, E2E encryption
- **Testing / build:** Jest, Playwright, Vitest, Vite, Webpack
- **In personal projects:** React 19, TanStack Query, FastAPI, Node.js, MCP, PWA
- **Earlier:** Vue / Nuxt, AngularJS
- **Languages:** Russian (native), English (technical: reading, writing, async chat)

## Experience

### Senior Frontend Engineer — Redux Externals · Mar 2022 — present

Corporate communications client with video calling · Remote · client and product under NDA

**Stack:** React, Redux Toolkit, TypeScript, Electron, WebSocket, WebRTC, TanStack Virtual, Jest, Playwright, MongoDB

- **Performance.** Moved the thread list to TanStack Virtual: scroll jumps dropped from 440 px to under 0.4 px on test channels with up to 5,000 threads. The feed holds 10k+ messages per thread without lag on low-end machines.
- **Video calls.** Made WebRTC meetings more resilient in the iOS web app: the microphone comes back after screen lock, and the connection recovers after the app runs in the background.
- **Electron.** Built detached chat windows: a thread in its own window, dragging between monitors, shared state across all windows over IPC.
- **Server load.** Batched read receipts: one request per second instead of one per message.
- **Quality and releases.** Maintain a regression suite of about 4,000 Jest tests and verify changes in Chromium, Firefox, Electron and on iOS. Before a release, triaged 129 open issues, picked out the blockers and set the fix order.

### Frontend Developer, Chat Lead — Bastyon · Sep 2020 — Nov 2021

Matrix-protocol chat product (formerly Pocketnet) · Remote · live at pocketnet.app

**Stack:** Vue.js, Matrix JS SDK, Synapse, Olm/Megolm E2E, Docker

- Built the whole Matrix chat product from scratch: six months alone, then led one full-time engineer.
- Direct & group chats, contact search across thousands of users, group admin, reply threads, OpenGraph link previews.
- End-to-end encryption: Olm/Megolm key verification, device cross-signing, encrypted attachments.

### Earlier experience · AZARA and NEO DOC ran in parallel with Bastyon · 2018 — 2021

- **NEO DOC** · 2021 · Frontend Engineer, MVP tech lead. Booking service: availability calendar, order forms. Vue.
- **AZARA** · 2020 — 2021 · Frontend Developer. Crypto exchange frontend with a real-time order book over WebSocket. Vue, Nuxt.
- **BoxExchanger** · 2019 — 2020 · Sole frontend developer. Exchange service: marketing site, trading demo and admin panel from scratch. Vue, Nuxt.
- **OptDyn / Subutai** · 2018 — 2019 · Frontend Developer. P2P cloud platform: marketplace and container backup UIs, PGP key generation in a browser extension, a 3D network globe in Three.js. AngularJS.

## Personal projects

- **Duty Engineer** · 2026 · https://duty.heiks.uk · a backend on-call night shift simulator: TypeScript, PixiJS, Go and Python running in the browser.
- **Front2Back** · 2026 · https://f2b.heiks.uk · learning platform: React 19, FastAPI, PostgreSQL, code editor with automated task checks.
- **Tykovka** · 2026 · https://kids.heiks.uk · offline-first PWA for toddlers (in Russian): 60+ mini games, automated tests play them through to the end.

## Education

Developer specialist, Computer Engineering — Polytechnic College, International University of Kyrgyzstan, 2015 — 2017
