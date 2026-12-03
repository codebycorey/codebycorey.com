# CodeByCorey

Personal blog and portfolio for Corey O'Donnell at [codebycorey.com](https://codebycorey.com). Astro (static) + React islands + Convex (view counts).

## Commands

```bash
pnpm dev            # Dev server
pnpm build          # Production build — the verify gate (no tests, no CI, no linter)
pnpm preview        # Preview production build
pnpm fonts:subset   # Regenerate subset Inter font: src/assets/fonts TTF -> public/fonts woff2
```

`tsc --noEmit` currently fails (satori element typing in `src/pages/og/[slug].png.ts`), so there is no typecheck script. `/ci-check` runs `pnpm build`.

## Layout

- `src/pages/` — file routing: `index`, `blog/index` (search island), `blog/[slug]`, `og/[slug].png.ts` (satori + resvg, build time), `rss.xml.ts`, `robots.txt.ts`, `404`
- `src/components/` — Astro components plus React islands (`BlogSearch`, `ConvexViewCount`, `ConvexListViewCount`, `ViewCount`, `ConvexClientProvider`)
- `src/lib/` — `navigation.ts` (sidebar/footer links), `search.ts` (fuzzy search), `session.ts` (localStorage session id for view dedupe)
- `src/content/blog/` + `src/content.config.ts` — posts and their Zod schema
- `src/assets/` — `images/<post-slug>/` (imported from MDX) and source fonts
- `convex/` — `schema.ts`, `pages.ts` (view-count query/mutation), `convex.config.ts` (rate limiter); `_generated/` is generated
- `scripts/subset-fonts.mjs` — font subsetting

Path alias: `@/*` -> `./src/*`.

## Content

- Posts are `src/content/blog/<slug>.mdx` with frontmatter `title`, `brief`, `date`.
- Images live in `src/assets/images/<slug>/` and are imported in the MDX.
- The post id (filename slug) is also the Convex view-count key (`slug` in `convex/pages.ts`); renaming a post resets its count.
- `drafts/blog/` is unpublished work. Do not publish, move, or edit drafts unless asked.

## Backend & deploy

- Convex is the only backend. Supabase is legacy; do not use it.
- Env var: `PUBLIC_CONVEX_URL` (the only one needed; see `.env.example`). Never read or print `.env*` files.
- Site deploys on Vercel (`.vercel/` is linked; likely on push to main, not verified).
- Convex functions deploy separately: `npx convex deploy`.

## Conventions

- Tailwind v3 with `@tailwindcss/typography`; Prettier (2-space, single quotes, es5 trailing commas, semicolons); pnpm; Node per `.node-version`.
- Shiki highlighting, catppuccin-mocha theme.
- Hydration: `BlogSearch` and the home list counts use `client:idle`; the post page view count uses `client:only="react"` (needs browser-only env).
- Analytics: Fathom script tag in `Layout.astro`.
- Security: CSP is `experimental.csp` in `astro.config.mjs` (hash-based). The Convex deployment URL is hardcoded in `connect-src`; update it if the deployment changes. `vercel.json` holds only the other security headers.

## Knowledge Map

- Backlog: `gh issue list` (only stale 2022 issues now; ask the user what to work on)
- Learnings and gotchas: `LEARNINGS.md`
- Content: `src/content/blog/`
