# MLM Platform (Frontend Prototype)

A **frontend-only** React + Vite + TypeScript single-page application (SPA) prototype for visualizing a Multi-Level Marketing (MLM) binary tree structure, role-based dashboard views, and wallet/analytics UI.

> **Note:** This repository contains **only the client-side frontend prototype** (demo data, React Context state, and client-side routing). No backend server, REST API, or database is included.

## Features

- **Client-Side Auth & Routing Flows** — Login, registration, and `ProtectedRoute` navigation backed by React Context (`AuthContext.jsx`) and browser storage/cookies (`js-cookie`).
- **Role-Based Dashboard Views** — Dashboard, Profile, Wallet UI, and Admin Panel views powered by `MLMContext.jsx` and `demoData.js`.
- **Binary Tree Visualization** — Interactive network hierarchy view built with `react-d3-tree`.
- **Charts & UI Animations** — Data charts via `chart.js` / `react-chartjs-2` and `recharts`, icons via `lucide-react`, toast alerts via `react-hot-toast`, and transitions via `framer-motion`.

## Tech Stack

- **Core:** React 18, Vite 5, React Router DOM 6, TypeScript 5
- **Styling & Motion:** Tailwind CSS 3, PostCSS, Autoprefixer, Framer Motion, Lucide React
- **Visualization & Utilities:** `react-d3-tree`, Chart.js (`react-chartjs-2`), Recharts, `date-fns`, `js-cookie`, `react-hot-toast`
- **Linting:** ESLint 9 (`typescript-eslint`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`)

## Project Structure

```
src/
├── components/
│   ├── Layout.jsx           # Main application shell/layout
│   └── ProtectedRoute.jsx   # Client-side route guard
├── contexts/
│   ├── AuthContext.jsx      # Client-side auth state
│   └── MLMContext.jsx       # Demo MLM tree/earnings state
├── pages/
│   ├── AdminPanel.jsx       # Admin view
│   ├── Dashboard.jsx        # Overview & analytics charts
│   ├── LoginPage.jsx        # Login screen
│   ├── Profile.jsx          # User profile view
│   ├── RegisterPage.jsx     # Registration screen
│   ├── TreeView.jsx         # Binary tree visualization (react-d3-tree)
│   └── Wallet.jsx           # Wallet & transaction UI
├── utils/
│   ├── auth.js              # Client-side auth helpers
│   └── demoData.js          # Mock/demo dataset
├── App.jsx / main.jsx       # Active SPA router and entry point
└── App.tsx / main.tsx       # Unused starter template files
```

## Setup & Available Scripts

### Installation

```bash
npm install
```

### Scripts (`package.json`)

- `npm run dev` — Starts the Vite development server (`vite`)
- `npm run build` — Builds the production bundle into `dist/` (`vite build`)
- `npm run lint` — Runs ESLint across the project (`eslint .`)
- `npm run preview` — Previews the production build locally (`vite preview`)

## Deployment Configuration

The repository includes `vercel.json` (rewriting `/(.*)` to `/index.html`) and `public/_redirects` for SPA client-side routing on static hosts. No environment variables are required for the demo prototype.

## Known Limitations

- **No backend or database:** All authentication, referrals, tree nodes, and wallet balances run strictly in client-side demo state without server persistence.
- **Duplicate entry files:** Both `App.jsx`/`main.jsx` (active application) and `App.tsx`/`main.tsx` (unused starter placeholder) are present in `src/`.
- **No automated tests:** No unit or integration test suite is configured in `package.json`.

## License

Not specified in repository (no `LICENSE` file is present).
