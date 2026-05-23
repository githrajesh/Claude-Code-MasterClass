# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"Pocket Heist" — a Next.js 16 / React 19 starter app used for the Claude Code Masterclass. It's a scaffold (most pages are placeholder shells); features are added during the course.

## Commands

- `npm run dev` — start Next.js dev server on http://localhost:3000
- `npm run build` — production build
- `npm start` — run the production build
- `npm run lint` — ESLint (uses `eslint-config-next` core-web-vitals + typescript)
- `npm test` — Vitest (jsdom + React Testing Library)
- `npx vitest run tests/components/Navbar.test.tsx` — run a single test file
- `npx vitest -t "renders the Create Heist link"` — run a single test by name

`npm test` runs Vitest in watch mode by default; use `npx vitest run` for a single CI-style pass.

## Architecture

**App Router with route groups.** Routing lives under `app/` and uses two parenthesized groups that do **not** appear in URLs but each apply their own layout:

- `app/(public)/` — splash, `/login`, `/signup`, `/preview`. Wrapped by `(public)/layout.tsx` (`<main className="public">`), no navbar.
- `app/(dashboard)/` — `/heists`, `/heists/create`, `/heists/[id]`. Wrapped by `(dashboard)/layout.tsx` which renders the `Navbar` above `<main>`.

When adding an authenticated page, place it inside `(dashboard)/`; when adding a public/unauthenticated page, place it inside `(public)/`. The root `app/layout.tsx` only sets `<html>`/`<body>` and global metadata.

**Path alias.** `tsconfig.json` maps `@/*` to the repo root, so imports look like `@/components/Navbar` or `@/app/globals.css`. Use this alias rather than relative paths.

**Components.** Each component is a folder under `components/` exporting via `index.ts` (e.g. `components/Navbar/{Navbar.tsx, Navbar.module.css, index.ts}`). Component-scoped styles use CSS Modules; app-wide styles live in `app/globals.css`.

**Styling.** Tailwind v4 via `@tailwindcss/postcss`. Theme tokens (`--color-primary`, `--color-body`, `--font-sans`, etc.) are declared in `app/globals.css` under `@theme {}` and consumed as Tailwind utilities (`bg-dark`, `text-body`, `font-sans`). Prefer adding new design tokens to `@theme` rather than hardcoding colors.

**Testing.** Vitest is configured (`vitest.config.mts`) with `environment: 'jsdom'`, `globals: true`, and `vite-tsconfig-paths` so the `@/` alias works in tests. `vitest.setup.ts` imports `@testing-library/jest-dom/vitest` for the extended matchers. Tests live under `tests/` mirroring source structure (e.g. `tests/components/Navbar.test.tsx`).
