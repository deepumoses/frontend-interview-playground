# Frontend Interview Playground

A ready-to-use multi-environment starter repository for frontend coding interviews and practice sessions. It keeps three independent setups side by side so you can immediately start coding in whichever stack an interview requires—without wasting time scaffolding boilerplate.

## Repository Structure

```text
frontend-interview-playground/
├── plain-html/    # Zero-build HTML, CSS, and JavaScript (no bundler)
├── vanilla-js/    # Modern Vanilla JS with ES modules and Vite HMR
└── react-app/     # React 19 with Vite HMR and oxlint
```

| Folder | Stack | Best Used For |
| --- | --- | --- |
| [`plain-html/`](./plain-html) | Plain HTML / CSS / JS | Prompts requiring zero tooling, simple DOM manipulation, or quick browser-only demos |
| [`vanilla-js/`](./vanilla-js) | Vite + Vanilla JS | Multi-file ES module Vanilla JS problems with instant hot reload |
| [`react-app/`](./react-app) | Vite + React 19 | React component, state management, hooks, and UI architecture interviews |

## Prerequisites

- **Node.js** (v20+ / v22+ recommended for Vite 8) and **npm** for `vanilla-js/` and `react-app/` (and `npx serve` if using the CLI for `plain-html/`).
- **VS Code Live Server** extension (optional, for instant browser reload in `plain-html/`).

---

## Folder Instructions

### 1. `plain-html/` (Zero-Build HTML/CSS/JS)

Contains standalone files with no build step or `package.json`:

- `plain-html/index.html` — Entry HTML page with `<div id="app"></div>`
- `plain-html/style.css` — Base CSS reset (`box-sizing: border-box`) and system font defaults
- `plain-html/script.js` — Client script loaded at the end of `<body>`

**How to run:**

- **Option A — VS Code Live Server (recommended):**
  1. Install the **Live Server** extension in VS Code.
  2. Right-click `plain-html/index.html` and select **Open with Live Server**.
- **Option B — CLI static server:**
  ```bash
  npx serve plain-html
  ```

---

### 2. `vanilla-js/` (Vite + Vanilla JS)

Scaffolded with Vite (`vanilla` template) for modern ES module development and fast HMR.

Key files:
- `vanilla-js/index.html`
- `vanilla-js/src/main.js`
- `vanilla-js/src/style.css`

**How to run:**

```bash
cd vanilla-js
npm install
npm run dev
```

**Available scripts:**
- `npm run dev` — Start the Vite dev server
- `npm run build` — Build production bundle to `dist/`
- `npm run preview` — Locally preview the production build

---

### 3. `react-app/` (Vite + React)

Scaffolded with Vite (`react` template) using React 19, `@vitejs/plugin-react`, and `oxlint`.

Key files:
- `react-app/index.html`
- `react-app/src/main.jsx`
- `react-app/src/App.jsx`
- `react-app/src/App.css` and `react-app/src/index.css`

**How to run:**

```bash
cd react-app
npm install
npm run dev
```

**Available scripts:**
- `npm run dev` — Start the Vite dev server
- `npm run lint` — Lint the project with `oxlint`
- `npm run build` — Build production bundle to `dist/`
- `npm run preview` — Locally preview the production build

---

## Interview Workflow Tips

- **Start clean on a new branch** for each practice prompt so `main` stays a clean template:
  ```bash
  git checkout -b practice/debounce-search
  ```
- **Reset after a session** back to the clean starter state:
  ```bash
  git checkout main
  ```
