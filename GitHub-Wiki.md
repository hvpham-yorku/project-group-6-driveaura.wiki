# DriveAura — Ontario Driving Learning Platform

> **EECS 2311 — Software Development Project | York University | Group 6**

DriveAura is a web-based learning platform for Canadian driving test preparation (G1, G2, G). It combines structured learning modules, real-time simulation, psychological readiness tools, and a gamified Aura Points system — going well beyond simple flashcard-style test prep.

---

## Table of Contents

1. [Product Vision](#product-vision)
2. [Vision vs. Reality — What Changed](#vision-vs-reality--what-changed)
3. [Features (Detailed)](#features-detailed)
4. [Aura Points System](#aura-points-system)
5. [Tech Stack](#tech-stack)
6. [Architecture Overview](#architecture-overview)
7. [Project Structure & Iteration History](#project-structure--iteration-history)
8. [Getting Started](#getting-started)
9. [Firebase Setup](#firebase-setup)
10. [Design System](#design-system)
11. [Team](#team)
12. [Related Documents](#related-documents)

---

## Product Vision

From the original project vision statement (see [ITR0 README](./ITR0/driveaura/README.md)):

> *"DriveAura is a web-based learning platform designed to assist individuals preparing for Canadian driving tests (G1, G2, G, M1, M2) and those seeking to refresh their knowledge of road safety. The platform utilizes a data-driven approach to education: users begin with a diagnostic quiz which generates a personalized report."*

### Original Planned Marketable Features

These four pillars were defined at project inception and guided development across all three implementation iterations:

| # | Pillar | Original Description |
|---|--------|---------------------|
| 1 | **Aura Points & Gamification** | Reward consistency and accuracy; lose points for failing or restarting modules; competitive leaderboard |
| 2 | **New-Generation Driving Modules** | EV / regenerative braking, semi-autonomous features, and EV-specific safety — addressing a gap in traditional driver education |
| 3 | **Psychological & Stress Management** | Road rage / stress simulation; users select de-escalation strategies and earn points; emotional preparedness alongside technical rules |
| 4 | **Interactive Hazard Simulation** | Video-based, driver's-POV simulation; users mark hazards in real-time (e.g. pedestrian stepping out, vehicle merging) |

### Target Users

| User Type | How DriveAura Helps |
|-----------|---------------------|
| First-time G1/M1 applicants | Structured G1 → G2 → G pathways, knowledge checks, and guided lessons |
| High school & post-secondary students | Gamified study system with leaderboard motivation |
| Drivers with lapsed or suspended licenses | Refresher modules and readiness assessments |
| Confident drivers seeking improvement | Hazard perception, examiner-mode grading, stress simulations |

### Competitive Positioning

| Platform | Limitation | DriveAura Advantage |
|----------|-----------|---------------------|
| g1.ca | Practice questions only | Full learning + simulation ecosystem |
| tests.ca | Static Q&A | Real-time hazard reaction training |
| Quizlet | Generic flashcards | Ontario-specific official sign imagery and MTO rubrics |

---

## Vision vs. Reality — What Changed

This section documents how the original vision evolved through three implementation iterations, based on the [group meeting notes](./ITR1/logs/group_meeting_notes.md) and the code delivered in each iteration.

### What Was Built vs. What Was Planned

| Original Vision | Implementation Status | Notes |
|-----------------|----------------------|-------|
| Diagnostic quiz → personalized report | **Partially built** | Module pathway exists (G1→G2→G); no dedicated "diagnostic" entry quiz generating a report |
| EV / autonomous technology modules | **Partially built** | Module system supports custom lesson content; no dedicated EV module in ITR3 lesson data |
| Psychological / stress simulation | **Reinterpreted** | Replaced by the **Drive Readiness Check** — a mental/physical scoring tool with hard-stop gate questions (alcohol, extreme fatigue), readiness tiers, and step-by-step reset strategies |
| Hazard perception video simulation | **Fully built** | Two modes: **reaction** (press SPACE at the right moment within a time window) and **direction** (choose Left / Right / Brake / Stay after clip ends); real dashcam clips |
| Aura Points leaderboard | **Points built; leaderboard is a stub** | Aura earning mechanics are complete; the `/leaderboard` page currently renders a placeholder — no live ranking UI yet |
| "Routes" page for driving test routes | **Pivoted in ITR3** | ITR1 and ITR2 had a `/routes` page; ITR3 replaced it with the richer **`/test-centres`** page (embedded Google Maps, per-centre watch-outs, route embeds) |
| Passenger test checklist | **Fully built** | Both `/test-checklist` (full pre-test readiness flow) and `/checklist` (G2/G criteria checklist) were delivered in ITR1 |
| Manual transmission trainer | **Fully built** | RPM-based engine simulation, keyboard controls, audio, scenarios, Aura Points for clean shifts, Firebase session logging |
| User as Examiner | **Fully built** | MTO-style rubric grading, minor vs major error classification, scenario-specific feedback, Aura Points on first correct verdict |
| Firebase Auth + data sync | **Fully built** | Email/password + Google login; module progress, Aura Points, manual shift sessions, and readiness checks all sync to Firestore |

### Key Pivots and Decisions (from meeting notes)

- **Jan 30**: Team split into three workstreams — modules/quizzes (Ronan/Gabriel), test routes (Salik/Tashi), checklist (Mobeen/Gabriel); Jira workspace set up
- **Feb 2**: Design direction finalized — "Night-Drive" aesthetic from Figma prototypes and hand sketches
- **Feb 4**: Tech stack locked — Cursor IDE, GitHub branching strategy, Next.js + Firebase
- **Feb 9**: Added scope: Data Visualization, User as Examiner, and login branch; brand identity finalized (logo, colour palette)
- **ITR2 → ITR3**: `/routes` page replaced by `/test-centres` with embedded maps; hazard perception and leaderboard route added

---

## Features (Detailed)

> All routes below require a logged-in account. Only `/` (home) and `/login` are public.

### Learn the Rules

#### Modules — `/modules`

A structured G1 → G2 → G learning pathway backed by Firebase Firestore.

- Modules are **sequentially locked**: completing an earlier module unlocks the next
- Progress is tracked via `localStorage` (always) and optionally synced to Firestore `userModuleProgress` collection when logged in — meaning progress persists across devices
- Each module may contain multiple **lessons**, navigated via `?lesson=` query parameter
- The last lesson in a module links to the matching quiz (`/quizzes/[moduleId]`)
- Completing a lesson calls `awardLessonPoints()` (+5 Aura) and saves completion state

Lesson types used across modules:

| Type | Description |
|------|-------------|
| Standard lesson | Text, images, and Ontario official sign imagery from `files.ontario.ca` |
| `G2CarExplorer` | Interactive 2×2 sprite-based car diagram with hotspot labels (front, left side, rear, top) |
| `AccidentModuleUI` | Accident scenario walkthrough with structured UI |
| `VehicleExplorer` | Vehicle component identification tool |

#### Quizzes — `/quizzes`

- Tabs filter quizzes by licence level: G1 / G2 / G
- Progress percentage calculated from `getPassedQuizIds()`
- Completing a quiz awards **+15 Aura Points** via `awardQuizPoints()`
- Quiz questions use official Ontario road sign images from `files.ontario.ca`

#### Progress Insights — `/data-visualization`

Visual analytics dashboard showing module completion and quiz performance to surface strengths and areas for improvement.

---

### Practice the Road

#### Passenger Test Checklist — `/test-checklist`

Full pre-test readiness flow. Generates a structured checklist report to help the user (or their accompanying passenger) confirm they're ready for a DriveTest appointment.

#### G2 & G Checklist — `/checklist`

Detailed pass/fail criteria checklist based on the MTO's passenger-test rubric for G2 and G road tests.

#### Drive Readiness Check — `/readiness-check`

A mental and physical state assessment tool — one of DriveAura's reinterpretations of the original "psychological stress simulation" pillar.

- **Gate questions**: Certain answers (e.g. alcohol consumption, extreme fatigue, medical emergency) trigger an **immediate hard stop** — the user is told not to drive regardless of other answers
- **Scoring**: `computeReadinessScore()` generates a 0–100 score with a tone label (Good / Caution / Danger)
- **Reset strategies**: Low-score results display step-by-step recovery strategies (e.g. box breathing exercise)
- Sessions are optionally saved to Firebase Firestore via `lib/firebase/readiness.ts`

#### Manual Shift Trainer — `/manual-shift`

An interactive manual transmission simulator — directly fulfilling the "new-generation driving skills" pillar.

- **Engine simulation**: `lib/manual-shift/engine.ts` models RPM, speed, and gear physics
- **Keyboard controls**: Keyboard input for clutch, gear shifts, and throttle
- **Audio**: Engine sound via `lib/manual-shift/audio.ts`
- **Scenarios**: Defined in `lib/manual-shift/scenarios.ts`
- **Aura**: Clean shifts earn **+20 Aura Points** (game category)
- **Firebase**: Sessions saved via `lib/firebase/manualShift.ts`; analytics events tracked when `MEASUREMENT_ID` is configured

#### Test Centres — `/test-centres`

A replacement for the earlier `/routes` page, providing richer information for GTA DriveTest locations.

- Per-centre data in `src/data/drivingCentres.ts`: embedded Google Maps, G2 and G route embeds, checkpoint strings, "watch-out" warnings
- Replaced the simpler `/routes` page that existed in ITR1 and ITR2

#### User as Examiner — `/user-as-examiner` and `/user-as-examiner/[scenarioId]`

Fulfills the "react to real road situations" angle with a cognitive flip — instead of being tested, the user *grades* a driver.

- Scenarios from `USER_AS_EXAMINER_SCENARIOS`; each has a `correctSeverity` (minor / major / pass)
- User reads a case study and submits a verdict using an **MTO-style rubric table**
- On **first correct submission**: `awardExaminerScenarioPoints()` awards **+12 Aura Points**
- Wrong answers show examiner feedback and MTO guidance; re-submission allowed but no further Aura awarded

#### Weather Training — `/weather-training`

Structured preparation content for low-visibility, rain, snow, and shifting road conditions.

#### Hazard Perception Training — `/hazard-perception-training`

Direct implementation of the original "interactive hazard simulation" vision pillar.

- Loads a random clip from `trainingVideoConfigs` (dashcam `.mov` files under `public/`)
- **Reaction mode**: Press SPACE to pause when a hazard is spotted; scored against time windows and thresholds
- **Direction mode**: After the clip ends, choose Left / Right / Brake / Stay
- A **Next** button loads another random clip for continued practice

---

### Personal Dashboard

#### Account — `/account`

Profile management, sign-in state, and DriveAura settings.

#### Leaderboard — `/leaderboard`

> **Current status: Placeholder.** The route exists and is auth-protected, but the page renders a stub UI. A full ranking display is planned for a future iteration. Aura Points are fully computed and Firestore-synced — the data layer is ready; only the display UI is missing.

---

## Aura Points System

Aura Points are DriveAura's unified gamification currency, defined in `src/lib/auraPoints.ts`.

### How Points Are Earned

| Action | Points | Function Called |
|--------|--------|----------------|
| Completing a lesson | +5 | `awardLessonPoints(moduleId, lessonId)` |
| Passing a quiz | +15 | `awardQuizPoints(quizId)` |
| Completing an assessment | +10 | *(assessment category)* |
| Clean manual shift / game action | +20 | *(game category)* |
| First correct User as Examiner verdict | +12 | `awardExaminerScenarioPoints(scenarioId)` |

Each award function checks whether the specific lesson/quiz/scenario has already been awarded (using localStorage keys) to prevent duplicate points.

### Storage & Sync

- **Primary store**: `localStorage` — always available, no login required
- **Cloud sync**: When the user is logged in, `lib/firebase/auraPoints.ts` syncs the total to `users/{userId}` in Firestore using `getDoc`/`setDoc` (merge), enabling cross-device persistence
- `getAuraPointsBreakdown()` returns a full breakdown by category

---

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Framework | [Next.js](https://nextjs.org/) App Router | ^15 |
| Language | TypeScript | — |
| Styling | [Tailwind CSS](https://tailwindcss.com/) | v4 (via `@tailwindcss/postcss`) |
| Backend / Auth | [Firebase](https://firebase.google.com/) | ^12 |
| Icons | [lucide-react](https://lucide.dev/) | — |
| Fonts | Geist / Geist Mono | via `next/font` |
| Dev server | Turbopack | via `next dev --turbo` |
| Project management | GitHub Classroom + Jira | — |
| Design prototyping | Figma | *(see [Related Documents](#related-documents))* |

---

## Architecture Overview

```
src/
├── app/                        # Next.js App Router
│   ├── layout.tsx              # Root layout — AppProviders, global CSS
│   ├── page.tsx                # Home page (Night-Drive hero + feature grid)
│   ├── config/
│   │   └── features.ts         # Central feature registry + protected routes list
│   ├── login/                  # Firebase Auth (email/password + Google)
│   ├── modules/                # Module hub + [moduleId] lesson pages
│   ├── quizzes/                # Quiz library + [quizId] pages
│   ├── user-as-examiner/       # Examiner scenarios + [scenarioId]
│   ├── hazard-perception-training/
│   ├── manual-shift/
│   ├── readiness-check/
│   ├── test-centres/
│   ├── data-visualization/
│   ├── leaderboard/            # ⚠ Currently a placeholder
│   └── account/
├── components/
│   ├── AppProviders.tsx        # Wraps AuthProvider + RouteAccessGate + Navbar + AuraToast
│   ├── Navbar.tsx
│   ├── G2CarExplorer.tsx       # Interactive car diagram (hotspot sprites)
│   └── test-centres/
├── data/
│   └── drivingCentres.ts       # GTA DriveTest centre data with map embeds
└── lib/
    ├── auraPoints.ts           # Core Aura logic (localStorage + category tracking)
    ├── core/                   # Types, in-memory repo, quiz/progress helpers
    ├── manual-shift/
    │   ├── engine.ts           # RPM / gear / speed physics
    │   ├── audio.ts            # Engine sounds
    │   └── scenarios.ts        # Scenario definitions
    ├── readiness/
    │   └── scoring.ts          # Gate questions + score computation
    └── firebase/
        ├── client.ts           # App/Auth/Firestore init; module progress sync
        ├── auraPoints.ts       # Firestore Aura sync
        ├── manualShift.ts      # Session persistence
        ├── readiness.ts        # Readiness check persistence
        └── analytics.ts        # Optional Firebase Analytics helper
```

### Route Access Control

`AppProviders` wraps every page with a `RouteAccessGate`. The list of auth-protected prefixes is centrally managed in `src/app/config/features.ts`:

```
/modules, /quizzes, /data-visualization, /test-checklist,
/readiness-check, /manual-shift, /checklist, /test-centres,
/user-as-examiner, /weather-training, /hazard-perception-training,
/account, /leaderboard
```

Unauthenticated users accessing any of these routes are redirected to `/login?next=[originalRoute]`.

---

## Project Structure & Iteration History

The repository is organized by iteration, each containing an independent Next.js application snapshot:

```
project-group-6-driveaura/
├── ITR0/driveaura/       # Skeleton — project setup, vision, placeholder routes
├── ITR1/driveaura/       # First implementation sprint
│   └── logs/
│       └── group_meeting_notes.md
├── ITR2/driveaura/       # Second sprint — readiness check, manual shift added
├── ITR3/driveaura/       # Current — full feature set (use this one)
└── README.md
```

> **Use `ITR3/driveaura/` for all development and demos.** Earlier iterations are preserved as historical snapshots.

### Iteration Changelog

| Area | ITR0 | ITR1 | ITR2 | ITR3 |
|------|------|------|------|------|
| Pages | Placeholder routes only | Modules, quizzes, login, routes, user-as-examiner, checklists, data-viz, account, weather | Adds readiness-check, manual-shift | Adds test-centres, hazard-perception-training, leaderboard; removes /routes |
| Home | Link list from feature config | Same | Full Night-Drive marketing layout with auth-gated links | Same as ITR2 (test-centres replaces routes in copy) |
| Firebase | Not present | Auth stub | Auth + Aura Points + readiness/manual shift persistence | Module progress sync added; expanded Firestore helpers |
| Gamification | Not present | Core Aura logic | Aura + per-category tracking | Aura + examiner scenario awards |
| Feature config | Iteration stubs | `features.ts` with iteration1 routes | Same | Restructured into `learningFeatures` / `practiceFeatures` / `accountFeatures` + `protectedRoutePrefixes` |
| Test Centres | Not present | `/routes` page (basic) | `/routes` page | Replaced by `/test-centres` with embedded maps + watch-outs |
| Leaderboard | Not present | Not present | Not present | Route exists; renders placeholder UI |

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later (includes npm)
- A Firebase project *(optional — see [Running Without Firebase](#running-without-firebase))*

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/EECS2311-YorkU/project-group-6-driveaura.git
cd project-group-6-driveaura

# 2. Navigate to the current iteration
cd ITR3/driveaura

# 3. Install dependencies
npm install
```

### Running the Development Server

```bash
# With Turbopack (faster, recommended)
npm run dev

# With standard Webpack (use if Turbopack causes issues)
npm run dev:webpack
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Script | Command | Description |
|--------|---------|-------------|
| `dev` | `next dev --turbo` | Dev server with Turbopack |
| `dev:webpack` | `next dev` | Dev server with Webpack |
| `build` | `next build` | Production build |
| `start` | `next start` | Serve production build |
| `clean` | `node scripts/clean-next.mjs` | Remove `.next` cache and build artifacts |

### Running Without Firebase

The app fully loads without a `.env.local` file. All learning, practice, and simulation features work using `localStorage` only. Only login, cross-device Aura sync, module progress cloud sync, and the leaderboard data layer require Firebase.

---

## Firebase Setup

### Step 1 — Create `.env.local`

Create a file named `.env.local` inside `ITR3/driveaura/`:

```bash
NEXT_PUBLIC_FIREBASE_API_KEY="your-api-key"
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN="your-project.firebaseapp.com"
NEXT_PUBLIC_FIREBASE_PROJECT_ID="your-project-id"
NEXT_PUBLIC_FIREBASE_APP_ID="your-app-id"

# Optional — enables storage and analytics:
# NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET="your-project.appspot.com"
# NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID="your-sender-id"
# NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID="G-XXXXXXXXXX"
```

Get these values from: **Firebase Console → Project Settings → Your Apps → Web App → SDK Setup and Configuration**

### Step 2 — Enable Authentication Providers

In the Firebase Console go to **Authentication → Sign-in method** and enable:

- **Email/Password** (required)
- **Google** (optional, but supported by the login UI)

### Firestore Collections Used

| Collection | Purpose |
|------------|---------|
| `users/{userId}` | Aura Points total (synced from localStorage) |
| `userModuleProgress` | Per-user lesson completion keys |
| `manualShiftSessions` | Manual shift session logs |
| `readinessChecks` | Readiness check results |

---

## Design System

DriveAura uses a **"Night-Drive"** visual identity — finalized in the Feb 2 and Feb 9 team meetings from Figma prototypes and hand sketches.

> The design philosophy: a focused, high-energy aesthetic rooted in automotive precision and late-night study comfort — reducing eye strain while maintaining urgency.

| Role | Name | Hex | Usage |
|------|------|-----|-------|
| Deep Background | Void Purple | `#0F051D` | Page background |
| Surface | Midnight Indigo | `#1C1132` | Cards, menus, panels |
| Primary Action | Crimson Spark | `#FF3B3F` | Buttons, calls-to-action ("ignition" metaphor) |
| Aura Accent | Electric Cyan | `#00F5FF` | Progress bars, active borders, Aura indicators |
| Primary Text | Ghost White | `#F5F5F7` | Headers and body text |
| Secondary Text | Lavender Mist | `#B8B0D3` | Descriptions, labels, accessible in dim conditions |
| Success / Complete | Neon Mint | `#39FF14` | Completed modules, success states |

---

## Team

**Group 6 — EECS 2311, York University**

| Member | Primary Area |
|--------|-------------|
| Ronan | Learning modules & quiz pathways |
| Gabriel | Learning modules & checklist |
| Tashi | Safety features & test routes |
| Ross | Safety features & modules |
| Mobeen | Extra features & UI |
| Salik | Extra features & test routes |

---

## Related Documents

> Replace placeholder links with your actual hosted URLs once uploaded to GitHub or your document platform.

| Document | Location / Link | Description |
|----------|----------------|-------------|
| **Group Meeting Notes** | [ITR1/logs/group_meeting_notes.md](./ITR1/logs/group_meeting_notes.md) | Sprint-by-sprint meeting minutes (Jan 16 – Feb 9, 2026) |
| **ITR0 README** | [ITR0/driveaura/README.md](./ITR0/driveaura/README.md) | Original project vision, user stories, marketable features |
| **ITR1 README** | [ITR1/driveaura/README.md](./ITR1/driveaura/README.md) | Iteration 1 docs — Firebase setup, Night-Drive design system |
| **ITR2 README** | [ITR2/driveaura/README.md](./ITR2/driveaura/README.md) | Iteration 2 docs |
| **ITR3 README** | [ITR3/driveaura/README.md](./ITR3/driveaura/README.md) | Current iteration quick-start guide |
| **Jira Board** | *(Add your Jira project URL)* | Sprint tasks, backlog, and velocity tracking |
| **Figma Prototype** | *(Add your Figma file URL)* | Night-Drive wireframes and component designs |
| **Client Meeting Video** | *(Add link to recording)* | Jan 23 client meeting recording |
| **User Stories** | *(Add link — index cards created Jan 23)* | Detailed user stories created in ITR0 sprint |
| **G2 Car Explorer Assets** | [ITR3/driveaura/public/g2-car-explorer/SOURCES.txt](./ITR3/driveaura/public/g2-car-explorer/SOURCES.txt) | Sprite sheet layout and hotspot configuration notes |
