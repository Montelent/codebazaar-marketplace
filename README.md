# CodeBazaar — Digital Marketplace Platform

A full-stack **CodeCanyon-style** marketplace for selling code, scripts, plugins, themes, and digital assets.

**Live example:** [codebazaar-marketplace.vercel.app](https://codebazaar-marketplace.vercel.app)

---

## Features

- Public storefront (home, search, categories, product pages, licenses, blog, CMS pages)
- Admin panel (products, categories, attributes, users, blog, pages, settings, colors/hero, footer menus, licenses, payments)
- Buyer account (purchases, downloads, wishlist)
- Stripe checkout for paid items + free products
- PostgreSQL (Supabase / Neon / any Postgres)
- NextAuth (credentials admin + optional Google)

---

## Tech stack

| Layer | Technology |
|--------|------------|
| Framework | **Next.js 16** (App Router) + TypeScript |
| UI | Tailwind CSS + Radix-style components |
| Database | **PostgreSQL** via `pg` (Supabase recommended) |
| Auth | NextAuth.js |
| Payments | Stripe |
| Cart / Wishlist | Zustand (persisted in browser) |
| Rich text | TinyMCE (admin editors) |

> Runtime data access uses **node-postgres (`pg`)**, not Prisma Client. A Prisma schema still exists under `prisma/` for reference only.

---

## Requirements

- **Node.js** 18.18+ (20 LTS recommended)
- **npm** 9+ or **pnpm** / **yarn**
- A **PostgreSQL** database (Supabase free tier works well)
- Optional: **Stripe** account, **Google OAuth** credentials

---

## 1. Download the project (source files)

### Option A — Git clone

```bash
git clone https://github.com/Montelent/codebazaar-marketplace.git
cd codebazaar-marketplace
```

### Option B — ZIP from GitHub

1. Open: [github.com/Montelent/codebazaar-marketplace](https://github.com/Montelent/codebazaar-marketplace)
2. Click the green **Code** button → **Download ZIP**
3. Unzip the archive and open the folder in a terminal:

```bash
cd codebazaar-marketplace-main
```

### Option C — ZIP of a release / branch

```bash
# Latest main as zip
curl -L https://github.com/Montelent/codebazaar-marketplace/archive/refs/heads/main.zip -o codebazaar-files.zip
unzip codebazaar-files.zip
cd codebazaar-marketplace-main
```

---

## 2. Install dependencies

```bash
npm install --legacy-peer-deps
```

---

## 3. Database setup (SQL)

### 3.1 Create a Postgres database

**Supabase (recommended)**

1. Create a project at [supabase.com](https://supabase.com)
2. Go to **Project Settings → Database**
3. Copy the **Connection string** (URI). Prefer the **Transaction pooler** (port `6543`) on Vercel serverless.

Example shape:

```text
postgresql://postgres.YOUR_REF:YOUR_PASSWORD@aws-0-REGION.pooler.supabase.com:6543/postgres
```

**Important:** If the password contains special characters (`@`, `#`, `%`, `&`, `*`), URL-encode them (e.g. `@` → `%40`).

### 3.2 Run the schema SQL

Use the file included in this repo:

```text
scripts/schema.sql
```

**In Supabase**

1. Open **SQL Editor**
2. Paste the contents of `scripts/schema.sql`
3. Click **Run**

**From your computer (psql)**

```bash
psql "YOUR_DATABASE_URL" -f scripts/schema.sql
```

### 3.3 Download / export SQL (backup of *your* live data)

After the site is running and you have products/orders, export a dump:

**Supabase Dashboard**

1. **Project Settings → Database**
2. Use **Database backups** or connect with any Postgres client

**Command line (full dump — schema + data)**

```bash
# Schema only
pg_dump "YOUR_DATABASE_URL" --schema-only -f codebazaar-schema-only.sql

# Data only
pg_dump "YOUR_DATABASE_URL" --data-only -f codebazaar-data-only.sql

# Full backup (schema + data)
pg_dump "YOUR_DATABASE_URL" -f codebazaar-full.sql
```

**Restore later**

```bash
psql "YOUR_DATABASE_URL" -f codebazaar-full.sql
```

> **Files ZIP** = application source (GitHub / `Download ZIP`).  
> **SQL** = database structure + optional data (`scripts/schema.sql` for empty install, or `pg_dump` for a full backup).

---

## 4. Environment variables

Copy the example file:

```bash
cp .env.example .env
```

Edit `.env`:

```env
# Required — PostgreSQL connection string
DATABASE_URL=postgresql://USER:PASSWORD@HOST:PORT/postgres

# Also set these to the same value if your host injects POSTGRES_* names
POSTGRES_URL=postgresql://USER:PASSWORD@HOST:PORT/postgres
POSTGRES_PRISMA_URL=postgresql://USER:PASSWORD@HOST:PORT/postgres

# Auth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=paste-a-long-random-string

# Admin login (credentials provider)
ADMIN_EMAIL=admin@codebazaar.com
ADMIN_PASSWORD=ChangeMeNow123!

# Public site URL
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_APP_NAME=CodeBazaar

# Stripe (optional for paid checkout)
STRIPE_SECRET_KEY=
STRIPE_PUBLISHABLE_KEY=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_WEBHOOK_SECRET=

# Google OAuth (optional)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

Generate a secret:

```bash
openssl rand -base64 32
```

On **Vercel**, add the same keys under **Project → Settings → Environment Variables** (Production + Preview). Use type **Secret** for passwords and `DATABASE_URL`. Redeploy after saving.

---

## 5. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

| URL | Purpose |
|-----|---------|
| `/` | Storefront |
| `/admin` | Admin panel |
| `/sign-in` | Login |
| `/account` | Buyer hub |
| `/api/health` | DB connection check |

Default admin: values of `ADMIN_EMAIL` / `ADMIN_PASSWORD`.

---

## 6. Deploy to Vercel

1. Push the repo to GitHub (or import this repository).
2. In Vercel: **Add New Project** → select the repo.
3. Set all environment variables (especially `DATABASE_URL` / `POSTGRES_URL`).
4. Set `NEXTAUTH_URL` and `NEXT_PUBLIC_APP_URL` to your production domain (e.g. `https://your-app.vercel.app`).
5. Deploy.

Health check after deploy:

```text
https://your-app.vercel.app/api/health
```

You should see `"postgresConnected": true` and a list of tables.

---

## 7. First admin tasks

1. Sign in at `/admin` with `ADMIN_EMAIL` / `ADMIN_PASSWORD`.
2. **Products** — add/edit items, prices, Free flag, main file URL, screenshots.
3. **Categories / taxonomy** — attributes per category.
4. **Settings** — site name, hero, colors, footer menus, announcement bar.
5. **Licenses** — Regular / Extended blurbs and pricing page copy.
6. **Pages & Blog** — CMS content with the rich text editor.

---

## 8. Project structure (high level)

```text
src/
  app/                 # App Router pages + API routes
    admin/             # Admin UI
    account/           # Buyer purchases, downloads, wishlist
    api/               # REST endpoints (products, orders, settings, …)
    item/              # Product detail
  components/          # UI, layout, editors, item cards
  lib/                 # db, auth, product-store, cart, wishlist
scripts/
  schema.sql           # Fresh Postgres schema
prisma/
  schema.prisma        # Reference schema only
```

---

## 9. Scripts

```bash
npm run dev      # Development server
npm run build    # Production build
npm run start    # Run production build
npm run lint     # ESLint
```

---

## 10. Troubleshooting

| Problem | What to try |
|---------|-------------|
| `postgresConnected: false` | Check `DATABASE_URL` encoding, pooler host/port, SSL |
| Saves not showing | Confirm `/api/health` lists tables; hard-refresh after deploy |
| Admin redirect loop | Set `NEXTAUTH_URL` + `NEXTAUTH_SECRET`; clear cookies |
| Stripe checkout fails | Set Stripe keys; free products skip Stripe |
| Download fails | Set **Main download file URL** on the product in Admin |

---

## License

MIT — original **CodeBazaar** branding. Do not use third-party trademarks or scraped assets from other marketplaces.

---

## Support

- Repository: [github.com/Montelent/codebazaar-marketplace](https://github.com/Montelent/codebazaar-marketplace)
- Issues: use GitHub Issues on that repository
