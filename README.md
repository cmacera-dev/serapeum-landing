# Serapeum Landing

Public landing page for **Serapeum** — an AI-powered knowledge library that unifies books, films, series and video games into a single offline-first personal collection, with natural-language discovery via *The Oracle*.

Live: <https://serapeum.app>

> Next.js 15.3.9 · React 19 · Tailwind CSS 4 · TypeScript (strict) · Vercel

---

## What is Serapeum?

Serapeum is a hybrid AI client that combines a personal offline library with cloud-powered discovery. Three pillars:

- **The Oracle** — Describe what you want in your own words. The Oracle understands intent, queries multiple catalogs in parallel (films, series, books, games) and synthesizes a curated answer. No keywords, no filters — just conversation.
- **My Vault** — Your personal collection lives on the device and works fully offline. Reactive updates, statuses, notes and categories.
- **Cloud Backup** — One-tap private backup and restore via Supabase Storage. No shared databases, no third-party access.

Serapeum is an academic project (Master's thesis / TFM).

---

## About this repository

This repo contains **only the public landing page** (`serapeum.app`). The mobile/desktop client and the AI backend live in separate repositories:

| Repository | Purpose | Stack |
|---|---|---|
| [`cmacera/serapeum-app`](https://github.com/cmacera/serapeum-app) | Cross-platform client (macOS, Android, iOS) | Flutter · Riverpod · Realm · GoRouter |
| [`cmacera/serapeum-api`](https://github.com/cmacera/serapeum-api) | AI orchestrator backend | Genkit · Node.js 22 · Zod · Vercel |
| `cmacera/serapeum-landing` (this repo) | Public landing + live Oracle demo | Next.js 15 · React 19 · Tailwind 4 |

---

## The live Oracle demo

The landing embeds a live, no-account-required demo that hits the same backend used by the Flutter app.

1. The user types a query in `OracleDemo.tsx`.
2. The client `POST`s `{ query, language }` to `/api/chat`.
3. `src/app/api/chat/route.ts` signs in to Supabase with a demo user, caches the JWT in module scope (best-effort across warm serverless instances), and proxies the request to `https://api.serapeum.app/orchestratorFlow`.
4. The response follows `AgentResponseSchema` — `{ message, data?: { featured?, media[], books[], games[] } }` — and renders as `ResultCard`s with type badges (`media` / `book` / `game`).

Behind the API, the Oracle pipeline runs: **Query → Router → Tavily → Extractor → Catalog APIs (TMDB / IGDB / Google Books) → Find best match → Detail fetch → Synthesizer → Response**. The pipeline is visualized as a vertical stepper in `Architecture.tsx`.

---

## Screenshots

| Mobile | Desktop |
|---|---|
| ![Mobile 1](public/screenshots/mobile-1.png) | ![Desktop 1](public/screenshots/desktop-1.png) |
| ![Mobile 2](public/screenshots/mobile-2.png) | ![Desktop 2](public/screenshots/desktop-2.png) |
| ![Mobile 3](public/screenshots/mobile-3.png) | |
| ![Mobile 4](public/screenshots/mobile-4.png) | |

---

## Tech stack

**This repo**
- Next.js 15.3.9 (App Router) · React 19 · Tailwind CSS 4
- TypeScript strict
- Supabase JS (server-side, demo-user auth for the proxy)
- Deployed on Vercel

**Wider ecosystem (referenced from the landing, not implemented here)**
- *Client*: Flutter, Riverpod, Realm, GoRouter
- *API & AI*: Genkit, Node.js 22, Zod, Langfuse
- *Cloud*: Supabase, Vercel, Sentry
- *External catalogs*: TMDB, Google Books, IGDB (Twitch), Tavily

---

## Internationalization

Spanish (default) and English, no external i18n library. Implemented with React Context plus a typed `as const` dictionary at `src/i18n/translations.ts`. The `ES | EN` toggle lives in `Nav.tsx`. The chosen language is forwarded to `/api/chat` and propagated to the upstream Oracle.

---

## Local setup

```bash
npm install
cp .env.example .env.local   # then fill in the values
npm run dev                  # http://localhost:3000 (or 3001 if 3000 is taken)
```

### Required environment variables

| Variable | Purpose |
|---|---|
| `SUPABASE_URL` | Supabase project URL (same project as the Flutter app) |
| `SUPABASE_ANON_KEY` | Supabase public anon key |
| `DEMO_USER_EMAIL` | Demo user used by `/api/chat` to obtain a JWT |
| `DEMO_USER_PASSWORD` | Demo user password — quote it in `.env.local` if it contains `#` |

In production these are configured under Vercel → *Settings → Environment Variables* (no quoting needed in the Vercel UI).

---

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build (must pass before deploying) |
| `npm run start` | Run the production build locally |
| `npm run lint` | Run ESLint |

---

## Project structure

```text
src/
├── app/
│   ├── api/chat/route.ts   # Server-side proxy → api.serapeum.app/orchestratorFlow
│   ├── globals.css         # Design tokens, Oracle bar animations, utilities
│   ├── layout.tsx          # Space Grotesk font, metadata, favicon
│   └── page.tsx            # Composes all sections
├── components/
│   ├── Nav.tsx             # Sticky nav, transparent → frosted on scroll
│   ├── Hero.tsx            # Particle background + Oracle bars + CTAs
│   ├── Context.tsx         # "Why Serapeum?" — problem / solution
│   ├── Features.tsx        # Three pillars + exported SectionHeader
│   ├── OracleDemo.tsx      # Live chat UI (calls /api/chat)
│   ├── Architecture.tsx    # Layer diagram + Oracle pipeline stepper
│   ├── TechStack.tsx       # Tech grid with real icons
│   ├── Screenshots.tsx     # CSS iPhone + MacBook frames
│   ├── Resources.tsx       # GitHub links to app + api repos
│   ├── Download.tsx        # APK / DMG / iOS coming soon
│   ├── Footer.tsx
│   ├── OracleBars.tsx      # 3-bar idle ↔ searching animation
│   ├── ParticleBackground.tsx  # Canvas particle system (ssr: false)
│   └── Providers.tsx       # LanguageProvider
└── i18n/
    └── translations.ts     # ES / EN dictionary (as const)
```

---

## Design system

Tokens are defined in `src/app/globals.css` under `@theme`:

| Token | Value | Usage |
|---|---|---|
| `--color-accent` | `#930df2` | Primary violet — buttons, glows |
| `--color-accent-light` | `#b060ff` | Lighter violet |
| `--color-cyan` | `#60c8ff` | Accent cyan |
| `--color-surface` | `#1e1e1e` | Cards |
| `--color-surface2` | `#141414` | Sections |
| `--color-text-muted` | `#bdbdbd` | Secondary text |

Font: **Space Grotesk** via `next/font/google`. Background: `#0d0d0d`.

---

## Deployment

- Hosted on **Vercel**, custom domain `serapeum.app`.
- Deploys are **manual**: run `vercel --prod` from a clean `main`. There is no Git integration on the Vercel project, so pushing to `main` does not deploy automatically.
- The PR title CI requires a `DEV-XXX` Linear ticket prefix on every pull request title.
- The upstream API (`https://api.serapeum.app`) lives in the [`serapeum-api`](https://github.com/cmacera/serapeum-api) repo on a separate Vercel project.

---

## Author

Carlos Martín Acera — [@cmacera](https://github.com/cmacera)
