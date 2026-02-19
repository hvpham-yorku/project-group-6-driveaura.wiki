# Getting Started

This page walks you through cloning the repo and running DriveAura locally.

---

## Prerequisites

- **Node.js** — Version **18.x** or **20.x** (LTS). Next.js 16 runs on Node 18+.
- **npm** — Comes with Node.js. The project uses npm (see `package-lock.json`).
- **Git** — To clone the repository.

Check your versions:

```bash
node -v   # e.g. v20.x.x
npm -v    # e.g. 10.x.x
```

---

## 1. Clone the repository

```bash
git clone https://github.com/<org>/project-group-6-driveaura.git
cd project-group-6-driveaura
```

Replace `<org>` with your GitHub organization or username.

---

## 2. Choose an iteration

The app is split by iteration. The main one to run is **ITR1** (latest). Use **ITR0** if you need the earlier iteration.

| Folder | Description |
|--------|-------------|
| `ITR1/driveaura/` | Current iteration (recommended) |
| `ITR0/driveaura/` | Previous iteration |

All steps below assume you are inside one of these app folders (e.g. `ITR1/driveaura`).

---

## 3. Install dependencies

From the **repo root**:

```bash
cd ITR1/driveaura
npm install
```

(Or use `ITR0/driveaura` if you are working on that iteration.)

---

## 4. Run the development server

```bash
npm run dev
```

Next.js will start the dev server (default: [http://localhost:3000](http://localhost:3000)). Open that URL in your browser. You should see the DriveAura home page and the central directory of feature pages.

Hot reload is enabled: edits to the code will refresh the app automatically.

---

## 5. Other useful commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server (default port 3000) |
| `npm run build` | Build for production |
| `npm run start` | Run the production build (run `npm run build` first) |

To use a different port:

```bash
npm run dev -- -p 3001
```

---

## 6. Environment variables

The app does **not** require any environment variables for basic local development. There are no `.env` files in the repo. If you add APIs or external services later, you can introduce a `.env.local` (and keep it out of version control).

---

## Troubleshooting

- **Port already in use** — Use another port: `npm run dev -- -p 3001`
- **Module not found / install errors** — Delete `node_modules` and run `npm install` again from `ITR1/driveaura` (or `ITR0/driveaura`).
- **Wrong folder** — Make sure you ran `npm install` and `npm run dev` from inside `ITR1/driveaura` or `ITR0/driveaura`, not from the repo root.

---

## Next steps

- [Home](Home) — Back to wiki overview  
- [Architecture](Architecture) — App structure and main modules