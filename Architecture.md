# Architecture

This page describes how the DriveAura app is structured. The content is based on **ITR1** (`ITR1/driveaura/`); ITR0 is similar but with fewer features.

---

## High-level overview

DriveAura is a **Next.js 16** app using the **App Router**. Each iteration (ITR0, ITR1) is a self-contained Next.js app under its own folder. There is no separate backend; data is in the frontend (TypeScript modules and static data) or will be added later.

- **Rendering:** Server Components by default; pages that need interactivity use `"use client"`.
- **Styling:** Tailwind CSS 4 with custom DriveAura design tokens.
- **Path alias:** `@/` resolves to `src/` (see `tsconfig.json`).

---

## Routes (pages)

URLs are defined by the **App Router**: each `src/app/<path>/page.tsx` is a route.

| Route | Purpose |
|-------|--------|
| `/` | Home — directory of all feature pages (reads `config/features.ts`) |
| `/modules` | Learning modules (placeholder) |
| `/quizzes` | Quizzes (placeholder) |
| `/data-visualization` | Data viz (placeholder) |
| `/test-checklist` | Test checklist (placeholder) |
| `/routes` | **Test Routes** — browse driving test centres, map, checkpoints |
| `/know-your-car` … `/manual-simulator` | Feature pages (many use `PlaceholderPage`) |

The **single source of truth** for feature links and grouping is `src/app/config/features.ts`: it exports `iteration1`, `iteration2`, `iteration3`, and `allFeatures`. The home page uses `iteration1` to render the main list; the Navbar can be extended to use this config.

---

## Key modules

### Root layout (`src/app/layout.tsx`)

- Loads **Geist** and **Geist Mono** from `next/font/google` and sets CSS variables.
- Renders the global **Navbar** and `{children}` (page content).
- Sets default **metadata** (title, description) for the app.

### Navbar (`src/components/layout/Navbar.tsx`)

- Client component (`"use client"`).
- Renders the “DriveAura” brand and a small set of links (e.g. Home). Can be expanded to use `config/features.ts` for full navigation.

### Feature config (`src/app/config/features.ts`)

- Exports arrays of `{ href, label }` for each iteration.
- Used by the home page and can be used by the Navbar or any dashboard.

### Placeholder pages

- Many feature routes (e.g. Modules, Quizzes, Account) render **PlaceholderPage** with a title and “Back to Home” link.
- **PlaceholderPage** (`src/components/PlaceholderPage.tsx`) is a simple reusable wrapper so new features can be stubbed quickly.

### Test Routes page (`/routes`)

- **Client component**: search, selected centre state, filtered list.
- **Data:** `src/data/drivingCentres.ts` — Ontario DriveTest centres (name, address, test type, map embed URLs, G2/G route URLs, checkpoints).
- **Layout:** Master–detail: left = list + search, right = map and details.
- **Components:**
  - **CentreCard** — one centre in the list; click to select.
  - **RouteDetails** — selected centre’s name, address, “Get Directions” link, embedded map(s), checkpoints.

---

## Data and types

- **`src/data/drivingCentres.ts`** — Array of `DrivingCentre` (id, name, address, testType, mapEmbedUrl, optional G2/G route URLs, checkpoints). Used only by the Routes page.
- **`src/lib/core/types.ts`** — Domain types: `User`, `Module`, `Quiz`, plus `ModuleCategory`, and default data (`DEFAULT_USERS`, `DEFAULT_MODULES`). Intended for future modules, quizzes, and Aura logic.

No database or API is used yet; everything is in-memory or static.

---

## Styling and theme

- **Tailwind CSS 4** is imported in `src/app/globals.css` with `@import "tailwindcss"`.
- **DriveAura design tokens** are defined in `globals.css` via `@theme inline`:
  - **driveaura-void** `#0F051D`, **driveaura-midnight** `#1C1132` (dark backgrounds)
  - **driveaura-crimson** `#FF3B3F`, **driveaura-cyan** `#00F5FF`, **driveaura-mint** `#39FF14`
  - **driveaura-ghost** `#F5F5F7`, **driveaura-lavender** `#B8B0D3`
- The **Test Routes** page uses these hex values directly for the “Night-Drive” look; other pages mostly use Tailwind’s zinc palette and dark mode.
- **Root layout** applies Geist font variables to the body; `globals.css` sets `--font-sans` and `--font-mono` in `@theme` to those variables.

---

## Build and runtime config

- **`next.config.ts`** — Enables the React Compiler (`reactCompiler: true`). No custom env or rewrites by default.
- **`tsconfig.json`** — `paths: { "@/*": ["./src/*"] }` so imports use `@/components/...`, `@/data/...`, etc.

---

## Summary diagram

```
┌─────────────────────────────────────────────────────────────┐
│  layout.tsx (fonts, metadata)                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Navbar (Home, …)                                      │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  children = app/**/page.tsx (route content)           │  │
│  │  • Home uses config/features.ts                        │  │
│  │  • /routes uses data/drivingCentres + routes components│  │
│  │  • Others use PlaceholderPage or custom UI             │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
         ↑ globals.css (Tailwind + DriveAura theme)
```

---

## Next steps

- [Home](Home) — Wiki overview  
- [Getting Started](Getting-Started) — Setup and run  
- [Contributing](Contributing) — Branching and PRs  