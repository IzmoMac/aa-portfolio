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

## Theming & UI System
- Theme is driven by CSS custom properties with OKLCH values and sRGB fallbacks.
  - Light tokens live in `:root`; dark overrides in `:root[data-theme="dark"]`.
  - Core tokens: `--bg-dark`, `--bg`, `--bg-light`, `--text`, `--text-muted`, `--highlight`, `--border`, `--border-muted`, `--primary`, `--secondary`, `--danger`, `--warning`, `--success`, `--info`.
  - For older browsers, sRGB fallbacks are defined; OKLCH overrides within `@supports (color: oklch(0 0 0))` in `src/styles/global.css`.
- Dark/light mode:
  - Initial theme is set inline in `src/components/BaseHead.astro` based on `localStorage` or `prefers-color-scheme` to avoid FOUC.
  - The `<html>` element carries `data-theme="light|dark"` and `color-scheme` is kept in sync.
  - A persistent toggle lives in `src/components/ThemeToggle.astro` and is included by `Header.astro`. It also supports the keyboard shortcut `t` and updates `aria-pressed`.
- Usage guidelines for styles:
  - Always reference theme vars (e.g., `color: var(--text)`, links `var(--primary)`, borders `var(--border-muted)`).
  - Do not hardcode colors in components; prefer tokens and `var(--box-shadow)` for elevation.
  - Background: the `body` owns the page background (gradient from `--bg-dark` to `--bg`). Keep component backgrounds transparent unless a card/surface (`background: var(--bg-light)`).

## Layout & Background
- `body` is a flex column with `min-height: 100svh` so the footer sits at the bottom when content is short.
- Gradient background is responsive (percentage-based) and should not be overridden at page/component level.
- Footer background is transparent to let the body gradient continue.

## Header & Footer
- Header (`src/components/Header.astro`):
  - Site mark uses self-hosted Cutive Mono (`.logo`).
  - Navigation: Home, Blog, About. Social area contains only a GitHub link to `https://github.com/izmomac` and the theme toggle.
- Footer (`src/components/Footer.astro`):
  - Copyright: `© YEAR Ismo Makkonen`. No other networks.

## Fonts
- Body font: Atkinson (self-hosted woff).
- Logo/accent font: Cutive Mono (self-hosted TTF) with local fallbacks.
- Preloads are declared in `BaseHead.astro`.
  - When adding fonts, include proper preload and `@font-face` in `src/styles/global.css`.

## Accessibility
- Theme toggle uses `aria-pressed` and supports keyboard (`t`).
- Tooltip on the toggle is positioned below and right-aligned; it’s revealed on hover or focus-visible and respects theme tokens.
- Prefer semantic HTML elements and visible focus states.

## Content & Components
- New pages should import and use `BaseHead`, `Header`, and `Footer` to inherit theme and layout.
- Cards/surfaces should use `background: var(--bg-light)`, `color: var(--text)`, and `box-shadow: var(--box-shadow)`.
- Dates and subdued text should use `var(--text-muted)`.

## Keyboard Shortcuts
- `t`: toggles light/dark mode (handled by `ThemeToggle.astro`).
