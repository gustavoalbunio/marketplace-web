# Marketplace Web

Seller panel for a marketplace. Sellers sign in, see store metrics for the last 30 days, and manage their product listings.

> **Status:** UI only. The screens are built with mock data and are not connected to an API yet.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000000?logo=shadcnui&logoColor=white)

## Screens

| Route | Screen |
|---|---|
| `/sign-in` | Sign in |
| `/sign-up` | Seller registration |
| `/` | Dashboard: products sold, products listed, visitors, and a visitors chart |
| `/products` | Product grid with status/category tags, plus search and status filter fields (listed, sold, canceled) |
| `/product/new` | Create a product |
| `/product/edit/:id` | Edit a product |

## Highlights

- **Two layouts** (auth and app) with nested routes using React Router's `createBrowserRouter`
- **Design system** built on shadcn/ui and Radix primitives (Avatar, Label, Select, Slot), wrapped in project components: `Input`, `Select`, `Textarea`, `Tag`, `Button`
- **Variants** with `class-variance-authority`, class merging with `tailwind-merge`
- **Charts** with Recharts through shadcn's chart component
- **Per-page titles** with `react-helmet-async`
- ESLint (Rocketseat config) and Prettier with the Tailwind plugin

## Getting started

**Requirements:** Node.js 18+ and Yarn.

```bash
yarn
yarn dev        # http://localhost:5173
```

| Script | What it does |
|---|---|
| `yarn dev` | Starts the Vite dev server |
| `yarn build` | Type-checks and builds for production |
| `yarn preview` | Serves the production build |
| `yarn lint` | Runs ESLint |

## Project structure

```
src/
├── components/          # Project components (Input, Select, Tag, LineChart…)
│   └── ui/              # shadcn/ui primitives
├── pages/
│   ├── _layouts/        # Auth and app layouts
│   ├── auth/            # Sign in, sign up
│   ├── app/             # Dashboard, products, create/edit product
│   └── routes.tsx
└── lib/utils.ts         # cn() helper
```

## Next steps

- Connect the screens to the marketplace API (auth, products, metrics)
- Data fetching and caching with React Query
- Form validation with React Hook Form + Zod
