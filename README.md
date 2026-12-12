# TempLink

**Temporary chat rooms that expire, without permanent accounts or phone numbers.**

[Live app](https://templink.in) · Built for the **E-Cell Startup Competition**

![Next.js](https://img.shields.io/badge/Next.js-14.2-000000?logo=nextdotjs&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?logo=cloudflare&logoColor=white)
![Durable Objects](https://img.shields.io/badge/Durable%20Objects-stateful-F38020?logo=cloudflare&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)

## Overview

TempLink is a guest-first communication app for conversations that do not need a permanent record. A host creates a room with a time limit and receives an 8-character code, a QR code, and a join link. Guests join with a temporary display name; no signup, phone number, or app install is required.

Each room is backed by its own Cloudflare Durable Object. Chat, presence, typing indicators, and room state travel over WebSockets. The object persists the room until its expiry alarm marks it expired, disconnects live sockets, and deletes its stored data.

The frontend is a Next.js 14 App Router PWA deployed to Cloudflare Workers through OpenNext. A Worker entry point routes room creation, validation, messages, and WebSocket upgrades to Durable Objects, then falls back to the Next.js handler for pages and other API routes. Optional account, feedback, and admin flows are included as prototype surfaces; guest rooms are the primary path.

## Key Features

- **Code, link, or QR joining.** Rooms use an 8-character code from an unambiguous alphabet that omits `0`, `O`, `1`, and `I`. The app generates a QR code and join link, and the scanner supports live camera input plus QR image upload. A scan fills the join form and still requires an explicit **Join Room** confirmation.
- **Real-time room channels.** Every room code maps to an isolated Durable Object that multiplexes WebSocket sessions, broadcasts messages and typing events, tracks participant presence, and reconnects clients with backoff after network loss. The client sends a heartbeat every 15 seconds.
- **Server-enforced ephemerality.** Room state and the latest 100 messages live in Durable Object storage until the room expires. The expiry alarm marks the room `EXPIRED`, emits a `room_expired` event, closes all sockets, and calls `deleteAll()`. A host can also end a room immediately, which closes the sockets and marks it `ENDED`.
- **SafeRoom moderation.** SafeRoom ships 29 curated English and Hindi/Hinglish rules across 8 categories, including threats, harassment, hate speech, slurs, and spam. Normalisation catches spaced characters and leetspeak; blocked messages never reach the room. Violations one and two produce warnings, the third terminates the room, and participants have independent warning counters. Messages are also rate-limited to five per second.
- **Room controls and inline files.** Hosts choose a 15, 30, or 60-minute preset or a custom duration, can require a room password, and can enable file sharing. The browser enforces a 10 MB limit, then sends files as base64 data URLs inside room messages; there is no object storage layer.
- **Post-room feedback and admin analytics.** The expired-room screen collects an anonymous rating, a would-use-again answer, and optional use-case text. A public endpoint exposes aggregate only, while an admin-key dashboard supports rating filters, search, and pagination over the feedback list.

## Tech Stack & Architecture

| Layer | Implementation |
| --- | --- |
| Frontend | Next.js 14.2.35 (App Router), React 18.3.1 |
| Styling and motion | Tailwind CSS 3.4.19, Framer Motion 11.18.2 |
| QR and scanning | qrcode.react 4.2.0, jsQR 1.4.0, native `BarcodeDetector` when available |
| Edge runtime | Cloudflare Workers, `@opennextjs/cloudflare` 1.14.0, Wrangler 4.125.0 |
| Room state | SQLite-backed Durable Objects, WebSockets, storage alarms |
| Language | TypeScript 5.9.3 |
| Testing | Node.js `node:test` with `tsx` |
| PWA | Hand-written service worker, web manifest, and offline shell |
| Optional data | D1 schema in `cloudflare/db/schema.sql`; not bound in `wrangler.toml` |

```mermaid
flowchart LR
    Browser["Next.js PWA<br/>room UI · QR scanner · WebSocket client"]
    Worker["Cloudflare Worker<br/>cloudflare/entry.ts"]
    Next["OpenNext handler<br/>pages · auth · feedback APIs"]
    DO["Room Durable Object<br/>sessions · moderation · TTL alarm"]
    Store[("Durable Object storage<br/>room state · latest 100 messages")]
    Assets["Workers Assets<br/>static bundles · PWA files"]

    Browser -->|"HTTPS"| Worker
    Browser <-->|"WSS /api/rooms/:code/ws"| Worker
    Worker -->|"room create · validate · messages"| DO
    Worker -->|"pages and other APIs"| Next
    Worker --> Assets
    DO <--> Store
```

### Room request flow

| Endpoint | Behaviour |
| --- | --- |
| `POST /api/rooms` | Generates the code and room ID, initialises the Durable Object, and sets the expiry alarm. |
| `GET /api/rooms/:code` | Returns the current room state from the object. |
| `GET /api/rooms/:code/validate` | Checks existence, expiry, termination, and capacity before a join. |
| `WS /api/rooms/:code/ws` | Upgrades to a WebSocket, registers the participant, and streams room events. |
| `POST /api/rooms/:code/messages` | Adds a message through the same moderation and rate-limit path as WebSocket messages. |

The Worker also serves `/_next/static/*`, the PWA files, and icons directly from Workers Assets. Everything else is delegated to the OpenNext handler, including the App Router pages, auth routes, and feedback routes.

A second Worker variant, `cloudflare/worker.ts`, is included for standalone API use and can optionally mirror room metadata into D1. The deployed entry point is `cloudflare/entry.ts`; D1 is not bound in the current configuration.

## Project Structure

```text
e-cell-startup-idea/
├── cloudflare/
│   ├── entry.ts                  Deployed Worker: assets, room API, WebSocket routing
│   ├── worker.ts                 Standalone Worker variant with optional D1 metadata
│   ├── durable-object/
│   │   └── Room.ts               Room state, sessions, moderation, expiration alarm
│   └── db/
│       └── schema.sql            Optional D1 schema, not wired into wrangler.toml
├── src/
│   ├── app/
│   │   ├── create/               Room creation form
│   │   ├── join/                 Code entry and join confirmation
│   │   ├── scan/                 Camera and image-upload QR scanner
│   │   ├── room/[roomCode]/      Live chat and expired-room screens
│   │   ├── admin/feedback/       Admin-key feedback dashboard
│   │   └── api/                  Rooms, auth, feedback, and admin endpoints
│   ├── components/               Chat, QR, SafeRoom, PWA, and UI components
│   └── lib/
│       ├── realtime.ts           WebSocket client with heartbeat and reconnect
│       ├── room-store.ts         In-memory store used by Next.js route handlers
│       ├── moderation/           Rule catalog, normalisation, and word filter
│       ├── auth.ts               In-memory users and sessions
│       └── feedback-store.ts     In-memory feedback and analytics
├── tests/                        Ten node:test files
├── public/                       Service worker, manifest, offline page, icons
├── wrangler.toml                 Worker, assets, and Durable Object bindings
├── next.config.mjs
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 20 or newer; Node.js 22 LTS is recommended for local development.
- npm.
- A Cloudflare account and Wrangler login for deployment.

### Install

```bash
git clone https://github.com/BitCrush777/e-cell-startup-idea.git
cd e-cell-startup-idea
npm ci
cp .env.example .env.local
```

On PowerShell, use `Copy-Item .env.example .env.local`.

The example environment file covers the public app URL, an optional Worker URL and WebSocket host, Cloudflare credentials, and placeholder Razorpay keys that are not used yet. Set `ADMIN_SECRET` yourself if you want the admin feedback dashboard; the API otherwise falls back to a committed development value.

### Run the UI

```bash
npm run dev
```

This starts Next.js on `http://localhost:3000`. The App Router API routes use an in-memory room store, so this mode is suitable for UI work and HTTP flow testing, not for exercising Durable Objects or the production WebSocket path.

### Run the full Worker locally

Build the OpenNext bundle, then start Wrangler with the repository's Worker entry point:

```bash
npm run build
npx wrangler dev
```

Wrangler serves the full app on `http://localhost:8787`, including Durable Objects, expiration alarms, and WebSockets. This path was smoke-tested for room creation, validation, page rendering, and a WebSocket message round trip.

> `npm run preview` starts OpenNext's generated worker, which does not export the repository's `RoomDurableObject`. Use `npx wrangler dev` for the full local room path.

### Deploy

```bash
npx wrangler login
npm run deploy
```

`npm run deploy` builds the Next.js app and the OpenNext bundle before deploying with Wrangler. The `APP_URL` and `NEXT_PUBLIC_APP_URL` values in `wrangler.toml` are set to `https://templink.in`; update them if you deploy under another domain.

A D1 database is not required for the current deployment. If you want to use the included schema, create a D1 database and add a `DB` binding to `wrangler.toml` before relying on `cloudflare/worker.ts`.

## Testing

```bash
npm test
```

The suite runs 10 files with the Node.js test runner. At the time of writing it reports **69 passing, 0 failing** tests. The cases cover room-code generation, plan capacity limits, room lifecycle and expiration helpers, SafeRoom rules and warning escalation, feedback validation and analytics, auth and password hashing, QR parsing, pricing copy, and the core demo flow.

These are unit and integration-style tests around the stores and libraries, not a browser end-to-end suite. A production build with `npm run build` also completes successfully. OpenNext prints a Windows compatibility warning; WSL is recommended if the local Cloudflare build behaves inconsistently.

## Media

No screenshots or GIFs are checked into the repository. The live app at [templink.in](https://templink.in) is the most direct walkthrough; the [How It Works](https://templink.in/how-it-works) and [Security](https://templink.in/security) pages describe the room flow and data model.

## Status & Limitations

- The live deployment is working. Room creation, validation, the room page, and the Worker WebSocket path were verified during this audit.
- Free early-access rooms are capped at 3 participants. The 10-member Pro and 25-member Business tiers are presented as planned; there is no payment gateway or billing integration.
- Account signup, login, and sessions use an in-memory store in the Next.js runtime. They reset on a restart or cold start, so guest rooms are the reliable path.
- Feedback records and the admin analytics view are also in-memory and reset with the Next.js runtime.
- The admin API uses `ADMIN_SECRET` when set, but falls back to a committed development key. Set a strong secret before exposing the dashboard.
- Room passwords are compared as plaintext in the Durable Object even though the field is named `passwordHash`. Chat and files use HTTPS/WSS transport but are not end-to-end encrypted.
- Attachments are stored inline as base64 inside room messages. There is no object storage, and the room keeps only the latest 100 messages.
- Manual room ending closes the sockets and marks the room `ENDED`; the expiry alarm is what deletes the stored room data.
- The included D1 schema is not connected to the deployed Worker. Current room state lives in Durable Object storage.

## Author & License

Built by **Sai Darshan K** ([@BitCrush777](https://github.com/BitCrush777)) with Anusuya S and Akastin R for the **E-Cell Startup Competition**.

No license file is included in this repository. Add a license before redistributing or reusing the code.
