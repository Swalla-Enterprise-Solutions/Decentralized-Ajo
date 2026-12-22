# DecentralisedAjo

A community-driven, rotating savings platform (an on-chain *ajo*) built on the Stellar network. Members pool
funds into a group, contribute each cycle, and take turns receiving the full payout — transparently and without
a middleman.

## Repository layout

This is a pnpm monorepo:

```
Decentralized-Ajo/
├── apps/
│   └── web/            # Next.js 16 app (App Router) — UI + API routes
│       ├── app/        # routes and route handlers (app/api/*)
│       ├── components/ # shared React components
│       ├── lib/        # utilities (cn helper)
│       ├── public/     # static assets
│       └── styles/     # global styles / design tokens
├── contracts/
│   └── ajo/            # Soroban (Rust) savings contract — see docs inside
├── package.json        # workspace root scripts
└── pnpm-workspace.yaml
```

## Features

- **Landing page** — value proposition and entry points.
- **Dashboard** — balances, next payout countdown, contribution history chart, recent activity, active groups.
- **Create group** — 5-step wizard (details, contribution settings, cycle timing, payout order, review).
- **Group detail** — cycle progress, member list, Soroban contract address, payout history.
- **My wallet** — profile, balances, group memberships, on-chain transaction history.
- **API routes** — `/api/auth`, `/api/contribute`, `/api/groups` (scaffolded for wallet auth, contributions
  and group management; currently return mock data).

## Tech stack

- Next.js 16 (App Router) + React 19 + TypeScript
- Tailwind CSS 4 with a dark theme
- Recharts for charts, Lucide for icons
- Soroban smart contracts on Stellar (see `contracts/ajo`)

## Getting started

```bash
# from the repository root
pnpm install
pnpm dev        # starts apps/web on http://localhost:3000
```

Other root scripts: `pnpm build`, `pnpm start`, `pnpm lint`.

## Design tokens

Theme colours live in `apps/web/styles/globals.css` as CSS variables (`--background`, `--card`, `--primary`),
with brand accents exposed as Tailwind colours (`stellar`, `indigo`, `success`, `warning`, `danger`).

## License

MIT
