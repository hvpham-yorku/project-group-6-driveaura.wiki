# DriveAura — Ontario Driving Learning Platform

> **EECS 2311 — Software Development Project | York University | Group 6**

DriveAura is a web-based learning platform designed to help Canadians prepare for their G1, G2, and G driving tests. It combines structured learning modules, gamification, real-time simulation, and psychological readiness tools into a single cohesive experience — going far beyond simple flashcard-style test prep.

---

## Table of Contents

1. [Product Overview](#product-overview)
2. [Features](#features)
3. [Tech Stack](#tech-stack)
4. [Project Structure](#project-structure)
5. [Getting Started](#getting-started)
6. [Firebase Setup](#firebase-setup)
7. [Design System](#design-system)
8. [Team](#team)
9. [Related Documents](#related-documents)

---

## Product Overview

### Who Is It For?

| User Type | How DriveAura Helps |
|-----------|---------------------|
| First-time G1/M1 applicants | Structured pathways, knowledge checks, and guided lessons |
| High school & post-secondary students | Gamified study system with leaderboard motivation |
| Drivers with lapsed/suspended licenses | Refresher modules and readiness assessments |
| Confident drivers seeking improvement | Hazard perception, examiner-mode grading, and stress simulations |

### What Makes DriveAura Different?

While platforms like **g1.ca**, **tests.ca**, and **Quizlet** provide practice questions and flashcards, DriveAura integrates:

- **Real-time hazard reaction testing** via dashcam-style video scenarios
- **Psychological preparedness** through a drive readiness scoring system
- **Modern vehicle technology education** covering EVs and semi-autonomous features
- **A unified gamified ecosystem** (Aura Points + Leaderboard) that rewards consistency

---

## Features

### Learn the Rules

| Feature | Route | Description |
|---------|-------|-------------|
| **Modules** | `/modules` | Personalized G1 → G2 → G learning pathways with structured lessons and Ontario road sign imagery |
| **Quizzes** | `/quizzes` | Short knowledge checks to reinforce concepts and track mastery progress |
| **Progress Insights** | `/data-visualization` | Visual analytics to understand your strengths and areas for improvement |

### Practice the Road

| Feature | Route | Description |
|---------|-------|-------------|
| **Passenger Test Checklist** | `/test-checklist` | Run complete pre-test checks and generate a readiness report |
| **G2 & G Checklist** | `/checklist` | Full checklist for passenger-seat test criteria (G2 and G level) |
| **Drive Readiness Check** | `/readiness-check` | Assess your mental and physical state, get a score, and follow step-by-step reset strategies |
| **Manual Shift Trainer** | `/manual-shift` | Practice shifting a manual transmission at the correct RPM using keyboard controls. Earn Aura for clean shifts |
| **Test Centres** | `/test-centres` | Explore Ontario DriveTest GTA centres, view embedded Google Maps, and find key watch-outs per location |
| **User as Examiner** | `/user-as-examiner` | Read real driving case studies, classify errors as minor or major on an MTO-style rubric, and earn Aura Points |
| **Weather Training** | `/weather-training` | Prepare for low-visibility, rain, snow, and shifting road conditions |
| **Hazard Perception Training** | `/hazard-perception-training` | Train reaction timing and hazard identification with dashcam-style crash scenarios |

### Personal Dashboard

| Feature | Route | Description |
|---------|-------|-------------|
| **Account** | `/account` | Manage your profile, sign-in state, and DriveAura settings |
| **Leaderboard** | `/leaderboard` | See how your Aura Points rank against other DriveAura users |

### Aura Points System

DriveAura's gamification layer — **Aura Points** — rewards correct quiz answers, clean gear shifts, first-time correct examiner verdicts, and consistent use. Points are stored locally and optionally synced to Firebase Firestore, making them persistent across devices when logged in. The global leaderboard surfaces the top earners across all users.

> All feature routes require a logged-in account (via Firebase Auth). The home page (`/`) and login page (`/login`) are publicly accessible.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | [Next.js 15](https://nextjs.org/) (App Router) |
| Language | TypeScript |
| Styling | [Tailwind CSS v4](https://tailwindcss.com/) |
| Backend / Auth | [Firebase](https://firebase.google.com/) (Auth + Firestore + optional Analytics) |
| Icons | [lucide-react](https://lucide.dev/) |
| Fonts | Geist / Geist Mono (via `next/font`) |
| Dev tooling | Turbopack (`next dev --turbo`), ESLint |
| Project Management | GitHub Classroom / Jira |

---

## Project Structure

The repository is organized by iteration (sprint), each containing an independent Next.js application snapshot:

```
project-group-6-driveaura/
├── ITR0/driveaura/       # Initial skeleton — project setup, vision
├── ITR1/driveaura/       # Iteration 1 — core modules, quizzes, checklist stubs
│   └── logs/
│       └── group_meeting_notes.md
├── ITR2/driveaura/       # Iteration 2 — login, leaderboard, expanded features
├── ITR3/driveaura/       # Iteration 3 — full feature set (use this one)
│   └── src/
│       ├── app/          # Next.js App Router pages and config
│       ├── components/   # Shared UI components (Navbar, AppProviders, etc.)
│       ├── data/         # Static data (driving centres, quiz questions, etc.)
│       └── lib/          # Firebase client, Aura Points helpers, utilities
└── README.md             # ← this file
```

> **ITR3 is the authoritative, most complete version.** All instructions below apply to `ITR3/driveaura/`.

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- npm (comes with Node.js)
- A Firebase project (for auth + data sync — see [Firebase Setup](#firebase-setup))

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

# With standard Webpack
npm run dev:webpack
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Script | Command | Description |
|--------|---------|-------------|
| `dev` | `next dev --turbo` | Start dev server with Turbopack |
| `dev:webpack` | `next dev` | Start dev server with Webpack |
| `build` | `next build` | Create a production build |
| `start` | `next start` | Serve the production build |
| `clean` | `node scripts/clean-next.mjs` | Remove `.next` cache and build artifacts |

---

## Firebase Setup

DriveAura uses Firebase for user authentication and optional cloud sync of Aura Points and module progress.

### Step 1 — Create a `.env.local` file

Create a file named `.env.local` inside `ITR3/driveaura/`:

```bash
NEXT_PUBLIC_FIREBASE_API_KEY="your-api-key"
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN="your-project.firebaseapp.com"
NEXT_PUBLIC_FIREBASE_PROJECT_ID="your-project-id"
NEXT_PUBLIC_FIREBASE_APP_ID="your-app-id"

# Optional — enable storage and analytics:
# NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET="your-project.appspot.com"
# NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID="your-sender-id"
# NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID="G-XXXXXXXXXX"
```

Get these values from: **Firebase Console → Project Settings → Your Apps → Web App → SDK Setup and Configuration**

### Step 2 — Enable Authentication Providers

In the Firebase Console, go to **Authentication → Sign-in method** and enable:

- **Email/Password** (required)
- **Google** (optional, but supported by the login UI)

### Running Without Firebase

The app will still load without a `.env.local` file. All learning, practice, and simulation features work locally (Aura Points are saved to `localStorage`). Only login, cloud sync, and the leaderboard require Firebase.

---

## Design System

DriveAura uses a **"Night-Drive"** visual identity — a focused, high-energy aesthetic rooted in automotive precision and late-night study comfort.

| Role | Color | Hex | Usage |
|------|-------|-----|-------|
| Deep Background | Void Purple | `#0F051D` | Page background, reduces eye strain |
| Surface | Midnight Indigo | `#1C1132` | Cards, menus, panels |
| Primary Action | Crimson Spark | `#FF3B3F` | Buttons and calls-to-action |
| Aura Accent | Electric Cyan | `#00F5FF` | Progress bars, active borders |
| Primary Text | Ghost White | `#F5F5F7` | Headers and body text |
| Secondary Text | Lavender Mist | `#B8B0D3` | Descriptions, labels |
| Success / Complete | Neon Mint | `#39FF14` | Completed modules, success states |

---

## Team

**Group 6 — EECS 2311, York University**

| Member | Area |
|--------|------|
| Ronan | Learning modules & quiz pathways |
| Gabriel | Learning modules & quiz pathways |
| Tashi | Safety features & test routes |
| Ross | Safety features & modules |
| Mobeen | Extra features & UI |
| Salik | Extra features & UI |

---

## Related Documents

> Links below should be updated with the actual URLs once uploaded to GitHub or your document hosting platform.

| Document | Description |
|----------|-------------|
| [Group Meeting Notes](./ITR1/logs/group_meeting_notes.md) | Sprint-by-sprint meeting minutes from January–February 2026 |
| [ITR0 README](./ITR0/driveaura/README.md) | Initial project vision and product description |
| [ITR1 README](./ITR1/driveaura/README.md) | Iteration 1 documentation |
| [ITR2 README](./ITR2/driveaura/README.md) | Iteration 2 documentation |
| [ITR3 README](./ITR3/driveaura/README.md) | Current iteration — full feature set |
| Jira Board | *(Add your Jira project URL here)* |
| Figma Prototype | *(Add your Figma file URL here)* |
| Client Meeting Video | *(Add link to recorded client meeting here)* |
| User Stories | *(Add link to user stories document here)* |
