# Repository Guidelines

## Project Structure & Module Organization
- Source lives in `src/`:
  - `pages/` for routes (`.astro`, `.md`, `.mdx`).
  - `components/` for reusable UI (`.astro`).
  - `layouts/` for page/post shells.
  - `content/` for blog posts (managed by `content.config.ts`).
  - `styles/` for global CSS.
  - `assets/` for images bundled at build.
- `public/` serves static assets verbatim (e.g., `favicon.svg`, fonts).
- Root config: `astro.config.mjs`, `tsconfig.json`, `package.json`.
- Deployment config: `wrangler.jsonc` (serves `dist/` via Cloudflare).

## Build, Test, and Development Commands
- `npm install`: Install dependencies.
- `npm run dev`: Start local dev server (default `http://localhost:4321`).
- `npm run build`: Build to `dist/` for production.
- `npm run preview`: Preview the production build locally.
- `npm run astro <subcmd>`: Run Astro CLI (e.g., `npm run astro -- check`).
- Deploy (Cloudflare, static): after `npm run build`, `npx wrangler pages deploy dist`.

## Coding Style & Naming Conventions
- Indentation: 2 spaces; UTF-8; LF line endings.
- Components: PascalCase in `src/components` (e.g., `BaseHead.astro`).
- Pages/routes: kebab-case in `src/pages` (e.g., `about.astro`, `rss.xml.js`).
- Exports/identifiers in TS: `camelCase` for variables/functions; `PascalCase` for types.
- Assets: hyphenated lowercase (e.g., `blog-placeholder-1.jpg`).
- Prefer small, focused components; colocate styles in `styles/` when global.

## Testing Guidelines
- No test framework is configured yet. For new logic:
  - Unit tests: add Vitest + `*.test.ts` near sources.
  - E2E/regression: consider Playwright against `npm run preview`.
- Keep content validation in `content.config.ts` schemas.

## Commit & Pull Request Guidelines
- Commits: short, imperative subject; optional type prefix (e.g., `Add:`, `Fix:`). Example: `Fix: 404 route metadata`.
- Branches: `feat/…`, `fix/…`, or `chore/…`.
- PRs: concise description, linked issue, before/after screenshots for UI, and preview URL if applicable.
- Keep PRs small and scoped; note any migration steps.

## Security & Configuration Tips
- Don’t commit secrets. Anything in `public/` is publicly served.
- Update `astro.config.mjs` `site` URL before deploy.
- Keep `wrangler.jsonc` `compatibility_date` current; deploy only from built `dist/`.
