# codebycorey.com

My portfolio website where I spend a lot of my time learning, experimenting, and building.

## Built Using

- **Framework**: [Astro](https://astro.build/)
- **CMS**: [MDX](https://github.com/mdx-js/mdx)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Database**: [Convex](https://convex.dev/)
- **Analytics**: [Fathom Analytics](https://link.codebycorey.com/fathom)

## Running Locally

This application written using Node.js v24 (see `.node-version`).

```bash
git clone git@github.com:codebycorey/codebycorey.com.git
cd codebycorey.com
pnpm install
cp .env.example .env
pnpm dev
```

Set `PUBLIC_CONVEX_URL` in `.env`; it is the only environment variable needed.
