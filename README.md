# Houcine.world

Houcine.world is a portfolio and project journal for work across software, design, education, and management. The site also includes a booking flow and a sign-in-protected workspace.

## Explore the project

- The public site includes a work portfolio, journal, and design pages.
- [`src/routes/manifest.ts`](src/routes/manifest.ts) lists the routes, and [`src/App.tsx`](src/App.tsx) shows how the public pages and workspace are wired together.
- [`src/pages/workspace/`](src/pages/workspace/) contains the workspace pages.

## Run locally

```sh
npm ci
npm run dev
```

For Supabase-backed features, configure `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` in `.env.local` using your development project. Use a publishable key for browser code. Some workflows also require the corresponding database schema and auth configuration.

Run `npm run lint` to check the code or `npm run build` to create the production bundle. The build runs the [Supabase project guard](scripts/ci/supabase-ref.mjs) before Vite.

## Stack

React, TypeScript, Vite, Tailwind CSS, shadcn/ui, and Supabase.
