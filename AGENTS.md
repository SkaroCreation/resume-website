# Repository Guidelines

## Project Structure & Module Organization
- `src/` — site source (pages, components, styles, scripts).
- `public/` — static assets served as-is (images, favicon, robots.txt).
- `build/` or `dist/` — compiled output (do not edit; gitignored).
- `tests/` — automated tests and fixtures.
- `scripts/` — local dev/build utilities.

Example: place shared UI in `src/components/`, page-specific styles in `src/pages/<page>/`.

## Build, Test, and Development Commands
- `npm install` — no dependencies needed; keeps scripts available.
- `npm run dev` — serve static site at `http://localhost:8000` via Python.
- `npm start` — serve via `npx serve .` (Node-based alternative).
- `npm run build` — no-op notice (static site; no build step).
- `npm test` — basic validation placeholder (extend as needed).
- `npm run deploy` — placeholder for your hosting workflow.

## Coding Style & Naming Conventions
- Indentation: 2 spaces; UTF-8 files; LF line endings.
- JS/TS: prefer ES modules, async/await, const/let; no unused vars.
- React/Vue/Svelte (if present): components in `PascalCase`, hooks/utilities in `camelCase`.
- Files: pages `kebab-case` (e.g., `about-me.tsx`), utilities `camelCase.ts`.
- CSS: use BEM (`.block__elem--mod`); colocate with component when practical.
- Lint/format: `npm run lint` and `npm run format` (Prettier + ESLint). Commit formatted code.

## Testing Guidelines
- Framework: none configured. Add lightweight checks (e.g., HTMLHint, Stylelint) in `tests/`.
- Name checks `*.test.js` and run via `npm test` once wired.
- Validate accessibility (e.g., axe) and links for key pages.

## Commit & Pull Request Guidelines
- Commit messages: imperative mood, short summary (≤72 chars), details below if needed.
  Example: `feat(hero): add CTA button on landing`
- Scope: use directory or feature (e.g., `build`, `docs`, `hero`).
- PRs: include clear description, linked issues (`Closes #123`), before/after screenshots for UI, and steps to verify.
- Keep PRs focused; update docs/tests alongside code.

## Security & Configuration Tips
- Do not commit secrets; use `.env.local` and example in `.env.example`.
- Review third-party script usage; prefer local copies in `public/`.
- Enable Dependabot/GitHub security alerts when available.

## Agent-Specific Notes
- Follow this guide for any automated patches.
- Do not modify generated `dist/` artifacts; change source in `src/` and rebuild.
