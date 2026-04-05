# Dr. Althea Store

A minimal Next.js App Router starter wired with TypeScript, ESLint, Tailwind CSS, Better Auth, Neon PostgreSQL, Drizzle ORM, and Zustand.

## Included

- Next.js app router
- TypeScript + ESLint
- Tailwind CSS v4 via PostCSS
- Better Auth server/client setup
- Neon Postgres connection through `@neondatabase/serverless`
- Drizzle ORM schema + config
- Zustand example cart store
- `products` table
- Seed script with sample Dr. Althea products
- Homepage that queries the database with Drizzle and renders the product list

## 1) Install dependencies

```bash
npm install
```

## 2) Configure environment variables

Copy the example file:

```bash
cp .env.example .env
```

Fill in:

- `DATABASE_URL`
- `BETTER_AUTH_SECRET`
- `BETTER_AUTH_URL`

## 3) Apply the schema

You can either run the included SQL migration directly against Neon, or generate/push with Drizzle.

### Option A: use the included migration

Run `migrations/0000_initial.sql` against your Neon database.

### Option B: use Drizzle

```bash
npm run db:push
```

## 4) Seed products

```bash
npm run db:seed
```

## 5) Start the app

```bash
npm run dev
```

Open `http://localhost:3000`.

## Better Auth note

This repo includes Better Auth wired to Drizzle using the PostgreSQL provider and a Next.js catch-all auth route at:

`/api/auth/[...all]`

If you want to evolve the auth schema further, Better Auth's CLI can generate or migrate the required auth schema for your setup.
