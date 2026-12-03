# Learnings

## Gotchas

- **Astro `client:load` still SSRs** — Components using `client:load` are server-rendered first, then hydrated. If a component depends on browser-only APIs or env vars not available at build time (like Convex's `PUBLIC_CONVEX_URL`), use `client:only="react"` to skip SSR entirely.
- **Astro islands are independent React roots** — Context cannot be shared across islands, so each island wraps itself in `ConvexClientProvider`. All islands share one module-level `ConvexReactClient` singleton (`getConvexClient()`), so there is still a single WebSocket despite multiple providers. Don't create a `ConvexReactClient` per island.
- **Astro `.env` overrides `.env.local`** — If a key exists in `.env` (even empty), it takes precedence over `.env.local`. Convex writes `CONVEX_URL` to `.env.local` but Astro needs `PUBLIC_` prefix for client access.
- **CSP `connect-src` wildcards don't cover `wss://`** — CSP lives in `experimental.csp` in `astro.config.mjs` and pins the exact Convex host (`https://` and `wss://`). Update both if the deployment changes.
- **Fathom tracks preview deployments** — Without domain filtering (dashboard firewall or `data-included-domains`), Vercel preview URLs inflate analytics.
