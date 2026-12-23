<div align="center">

# Visualize

**Multi-workshop online print shop — Ultranet Print SUARL, Cameroon**

Customers configure a product, see the exact price, design it in the browser and order from one or several print shops in a single cart.<br>
Each print shop runs its catalogue and orders from a back-office; the platform validates workshops, takes a commission and pays them out.

**English** · [Français](README.fr.md) · [Deutsch](README.de.md)

![Next.js 16](https://img.shields.io/badge/Next.js-16-000?logo=nextdotjs)
![React 19](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)
![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-336791?logo=postgresql&logoColor=white)
![Prisma 7](https://img.shields.io/badge/Prisma-7-2d3748?logo=prisma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ed?logo=docker&logoColor=white)
![CI](https://img.shields.io/badge/CI-lint%20%C2%B7%20types%20%C2%B7%20tests%20%C2%B7%20e2e-2ea44f?logo=githubactions&logoColor=white)

</div>

---

> **This repository holds the project documentation only.** The source code is kept in a private repository; file paths quoted below refer to it.

> **Status — December 2026.** Storefront, design editor, back-office and marketplace (workshops, split orders, ledger, payouts, disputes, statistics) are delivered and covered by tests. **Not yet live:** online Mobile Money payment (Notch Pay, waiting for merchant keys) and the production deployment (lot 8: reverse proxy, HTTPS, security headers). See [Status and roadmap](#status-and-roadmap).

## At a glance

| | |
|---|---|
| **Users** | Customers (storefront, FR · EN · DE), print-shop teams (back-office, FR), platform operator |
| **Business model** | Marketplace: the platform collects payment, keeps a commission frozen at order time, pays each workshop out from an append-only ledger |
| **Stack** | Next.js 16 (App Router) · React 19 · TypeScript 6 strict · Tailwind 4 · Prisma 7 · PostgreSQL 17 · SeaweedFS (S3) · NextAuth 4 · zod 4 |
| **Runtime** | Docker Compose, one root `.env`, no service on its default port |
| **Quality gates** | ESLint, `tsc` on every workspace, 421 unit tests (Vitest), 23 end-to-end journeys (Playwright), all in CI |
| **Money** | Whole CFA francs (XAF), prices excluding VAT, rates in basis points |

## Contents

- [Product scope](#product-scope)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Domain model](#domain-model)
- [Security](#security)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Back-office access](#back-office-access)
- [Development workflow](#development-workflow)
- [Testing and CI](#testing-and-ci)
- [Operations](#operations)
- [Status and roadmap](#status-and-roadmap)
- [Troubleshooting](#troubleshooting)
- [Project layout](#project-layout)

## Product scope

- **Storefront** — catalogue with filters by category, print shop, city and price; live price simulator; free in-browser design editor with print-ready PDF (3 mm bleed); one cart across print shops; customer account with Google or Facebook sign-in; nothing a guest designed is lost at sign-in.
- **Back-office** — order queues with allowed transitions only, numbered invoices, refunds; catalogue management (bulk actions and prices, scheduling, margin simulator, history with restore, review queue, media library); storefront CMS (hero, pages, settings, e-mails); team with five roles and mandatory 2FA for administrators.
- **Marketplace** — workshop onboarding with legal documents and tax-document expiry, per-workshop data isolation, split checkout, commission, ledger and payout batches, disputes with funds held, trust badge, statistics.

<details>
<summary><strong>Full feature catalogue</strong></summary>

**Storefront (`apps/vitrine`)**

| | |
|---|---|
| **Catalogue** | Categories and sub-types, international standard sizes, photo galleries, books in every format; vertical filter for all products (category, print shop, city, price, sale, express), active-filter chips, sort, “load more”, quick view, search across products, categories and print shops, recently viewed, “often ordered together”, verified customer reviews, FAQ, structured data for search engines, partners, scroll animations |
| **Print shops** | “Our print shops” page filtered by city, a page for each print shop (cover, logo, description, specialties, products), “Printed by” on every product, filter and sort by print shop in categories, online sign-up for a workshop, “My workshop” in the back office, reminders and suspension at tax-document deadlines |
| **Live price** | Every option, quantity break and page count updates the price immediately; prices are shown excluding VAT, in CFA francs |
| **Promotions** | Struck-through prices with start and end dates, promo codes at checkout |
| **Express and setup** | Optional express production with an earlier ready date; fixed setup fee per line |
| **Design editor** | Free, no account needed: text, images, shapes, QR codes, templates; italic, underline, spacing, line height, outline, shadow, opacity, rotation, page alignment, image flip and adjustments; live preview of the printed piece; RGB print PDF with 3 mm bleed |
| **Checkout** | One cart across print shops, one order per print shop; each print shop's own delivery zones (free above a threshold) or pickup there; cash or off-site Mobile Money recorded by the print shop (online Mobile Money via Notch Pay: pending merchant keys) |
| **Customer account** | Email and password, Google or Facebook (one click at sign-up, buttons shown only when the keys are set); reset by email; orders, designs, profile, addresses, signed-in devices; deleting the account only deactivates it, and signing up again with the same address restores it with its data |
| **Nothing is lost** | A guest's design and basket are kept when they sign in, even after activating the account on another device |
| **Languages** | French, English and German, with translated product data and e-mails |

**Back-office (`apps/back-office`)**

| | |
|---|---|
| **Dashboard** | Revenue, orders to handle, best sellers; sidebar with live "to handle" badge, order search |
| **Orders** | Work queues, allowed steps only, files to download, EXPRESS badge, counter payments, gapless numbered PDF invoices, refunds, internal notes |
| **Catalogue** | Products, options, surcharges, quantity breaks, min/max/step quantities, production time, photo gallery, sale price, per-product FAQ in three languages; product list with search, filters (category, status, missing photo, translation or production time) and sorting (sales and views over 30 days, completeness), bulk actions (publish, unpublish, change category, apply or remove a sale), completeness gauge with a checklist on each product page, one-click duplication (options, quantity breaks and photos included, offline), bulk prices by percentage with rounding or by CSV file (export, edit, re-import), option surcharges included, always previewed before applying and logged; signed-link preview of an offline product on the storefront, scheduled publishing, cost prices and a price and margin simulator (commission included), per-product history with one-click restore of a version; platform review of new marketplace products, temporary pause with a storefront notice, media library (folders, alt text, "used in…", replace everywhere) and drag-and-drop ordering of products and categories |
| **Reviews** | Moderation of customer reviews (publish, reject, public reply), scoped to each print shop |
| **Speed** | Real-visitor Core Web Vitals (75th percentile, phone and desktop, slowest pages) |
| **Promotions** | Promo codes (% or amount, dates, minimum, usage limits, categories) with usage and revenue per code |
| **Home page** | Hero slides: order, visibility, categories, free offers with photo and translations, autoplay duration |
| **Storefront settings** | Shop details, hours, texts in three languages, delivery zones, legal identity and VAT, social links, customer e-mails with test send |
| **Team** | Five roles (administrator, operator, designer, cashier, catalogue manager), two-factor authentication required for administrators, invitations by e-mail, personal alerts (new order, payment, cancellation) |
| **Workshops** | Marketplace: create, approve, reject with a reason, suspend and reactivate partner print shops (e-mail on every decision), a mandatory legal file from creation (trade register, taxpayer card, tax compliance certificate, latest tax receipt, manager ID) reviewed document by document with an expiry date for tax documents — no activation without a complete file —, commission, payout account, members and owner; each workshop sees only its own products, orders, payments and promo codes, with a switcher for people who run several |
| **Payouts** | Append-only ledger per workshop (sale, commission, refund, payout, correction with a reason); a sale becomes payable 7 days after delivery, from 5,000 XAF; the platform prepares a batch (CSV file for bulk Mobile Money or bank transfer), records each transaction reference or failure (the amount returns to the balance), and the workshop is told by e-mail; monthly PDF statement; monthly reconciliation of collected money against the ledger; payout accounts changed less than 7 days ago are flagged before sending |
| **Trust** | Every order records its promised date (working days Monday to Saturday, express included) and when it was ready; the customer reports a problem on a paid order up to 14 days after delivery, talks with the print shop and the platform on the order page (e-mail at each reply), and the platform decides (refund recorded in the ledger, amicable settlement, rejection) — the sale is not paid out while the claim is open; print shop rating from published reviews, on-time rate, “Recommended” badge and ranking on the print shops page; trust card in “My workshop” explaining what is missing for the badge |
| **Statistics** | Each print shop’s “Statistics” page over 30 days, 3 months or 12 months, compared with the previous period: revenue, net after commission, paid orders, average basket, revenue chart by day, week or month, sales by category, new and returning customers, delivery or pickup, on-time rate, average production time and orders late right now, rating, refunds and claims; per-product table with product-page views (an anonymous daily counter) and conversion, CSV export. Marketplace overview for the platform: volume, commission, active, new and pending print shops, volume by city and a comparison table of every print shop, each opening its own statistics |
| **Audit log** | Who changed what and when, with before and after values |

</details>

## Screenshots

<table>
<tr><td width="50%" valign="top"><img src="docs/captures/vitrine-accueil.png" alt="Storefront — home"><br><sub>Storefront — home</sub></td><td width="50%" valign="top"><img src="docs/captures/vitrine-produit.png" alt="Product page with live price"><br><sub>Product page with live price</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/captures/vitrine-editeur.png" alt="Design editor with live print preview"><br><sub>Design editor with live print preview</sub></td><td width="50%" valign="top" align="center"><img src="docs/captures/vitrine-mobile.png" alt="Mobile product page" width="230"><br><sub>Mobile product page</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/captures/bo-tableau-de-bord.png" alt="Back-office — dashboard"><br><sub>Back-office — dashboard</sub></td><td width="50%" valign="top"><img src="docs/captures/bo-commandes.png" alt="Order queues"><br><sub>Order queues</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/captures/bo-statistiques.png" alt="Workshop statistics"><br><sub>Workshop statistics</sub></td><td width="50%" valign="top"><img src="docs/captures/bo-prix-en-masse.png" alt="Bulk prices: preview with option surcharges"><br><sub>Bulk prices: preview with option surcharges</sub></td></tr>
</table>

<sub>Captured from the local stack with the seeded demo data.</sub>

## Architecture

```mermaid
flowchart LR
  C[Customer browser] -->|HTTPS| V[Storefront<br>Next.js]
  S[Workshop staff] -->|HTTPS| B[Back-office<br>Next.js]
  V --> K[packages/backend<br>business rules]
  B --> K
  B -. scheduled tasks<br>every minute .-> B
  K --> P[(PostgreSQL 17)]
  K --> F[(SeaweedFS<br>S3 files)]
  K --> M[SMTP<br>e-mails]
  X[backup service] -. daily .-> P
  X -. daily .-> F
```

### Key decisions

| Decision | Why |
|---|---|
| **Business rules live only in `packages/backend`** (`server/` server-only, `shared/` pure and browser-safe) | Storefront and back-office cannot drift; the two apps never import each other |
| **The server recomputes every amount** under a row lock (`SELECT … FOR UPDATE`) before an order or cart change is saved | The browser only displays prices; tampered requests cannot change what is charged |
| **Integer money, rates in basis points** | No floating-point rounding in prices, commissions or VAT |
| **Append-only ledger enforced by a database trigger** | Payouts are auditable; corrections are new entries with a reason, never edits |
| **Commission frozen on the order** | Changing a workshop's rate never rewrites past sales |
| **Content cache keyed on a version bumped by database triggers** | Storefront pages are served from cache and refresh the moment catalogue or settings change, without manual purges |
| **Scheduled work runs inside the back-office** (`instrumentation.ts` calls HMAC-protected task routes) | No extra cron container; scheduled publications every minute, tax-document deadlines every six hours |
| **One root `.env`, non-default ports** | One place to configure every service; no clash with other local stacks |
| **Accounts are deactivated, never deleted** | Orders, invoices and the ledger keep their history; signing up again restores the account |

## Domain model

| Area | Main entities |
|---|---|
| Identity | `User`, `Account`, `Session`, `PasswordToken`, `LoginFailure` |
| Marketplace | `Workshop`, `WorkshopMember`, `WorkshopDocument` |
| Catalogue | `Category`, `Subcategory`, `Product`, `ProductOption`, `PriceTier`, `File` (media), `Review`, `ProductView` |
| Design | `Design` (editor document, kept across sign-in) |
| Sales | `Cart`, `CartItem`, `Checkout` (one payment) → `Order` per workshop → `OrderItem`, `OrderStatusHistory`, `Payment`, `PromoCode` |
| Money | `LedgerEntry` (append-only), `PayoutBatch`, `Payout` |
| Trust | `Dispute`, `DisputeMessage` |
| Platform | `SiteSettings`, `Page`, `ContentVersion`, `AuditLog`, `OutboundMessage`, `WebhookEvent`, `WebVital` |

The schema is in `packages/backend/prisma/schema.prisma`; every change ships as a reviewed SQL migration.

## Security

- **Passwords** hashed with scrypt (N = 2¹⁵), compared in constant time; 5 failed sign-ins within 15 minutes lock the address.
- **Two-factor authentication** (TOTP) required for administrators, with ten single-use recovery codes.
- **Authorisation on the server**: every back-office page and action goes through a permission guard; every query is scoped to the current workshop; platform-wide permissions only apply from the operator workshop.
- **Signed links and task calls** use HMAC-SHA-256 with constant-time comparison (product previews, scheduled tasks).
- **Secrets** (database, storage, auth, payment keys) live only in `.env`, never in the database or the repository; logs redact sensitive fields.
- **Uploads** are size-limited and stored in S3-compatible storage; customer files are private, public images are served through resized variants.
- **Pending for production (lot 8):** reverse proxy with HTTPS, security headers, request rate limiting, OWASP ASVS L2 review.

## Getting started

Requirements: Docker with Compose; Node.js ≥ 22.12 for tests and tooling.

```bash
cp .env.example .env     # set POSTGRES_PASSWORD, STORAGE_SECRET_KEY, NEXTAUTH_SECRET (32+ characters)
docker compose up --build --watch
```

| Service | Address | Variable |
|---|---|---|
| Storefront | http://localhost:4310 | `VITRINE_PORT` |
| Back-office | http://localhost:4318 | `BACKOFFICE_PORT` |
| Test mailbox (Mailpit) | http://localhost:4314 | `MAILPIT_UI_PORT` |
| PostgreSQL | 127.0.0.1:4311 | `POSTGRES_PORT` |
| S3 storage | http://localhost:4312 | `STORAGE_PORT` |

`compose.override.yml` (loaded automatically) runs both apps in development mode with file sync and opens ports on `127.0.0.1` only. A starter catalogue of Ultranet Print products is seeded on first start. `docker compose -f compose.yml up --build` runs the production images.

## Configuration

Everything lives in one root `.env` (template: `.env.example`). Shop settings edited in the back-office (name, phone, hours, delivery, VAT, texts) override `.env` without a redeploy; an empty field falls back to `.env`.

| Group | Variables |
|---|---|
| URLs, ports, runtime | `VITRINE_URL`, `BACKOFFICE_URL`, `*_PORT`, `BUSINESS_TIMEZONE`, `LOG_LEVEL` |
| Database and storage | `POSTGRES_*`, `STORAGE_*`, `UPLOAD_MAX_MB`, `EXPORT_MAX_MB`, `DOCUMENT_MAX_MB` |
| Sales defaults | `CURRENCY`, `TAX_RATE_BPS`, `DELIVERY_FEE`, `PICKUP_ADDRESS`, `CONTACT_PHONE`, `OPENING_HOURS` |
| Sign-in and messages | `NEXTAUTH_SECRET`, `GOOGLE_CLIENT_*`, `FACEBOOK_CLIENT_*`, `SMTP_*`, `EMAIL_FROM`, `MESSAGING_PROVIDER` |
| Payment | `NOTCHPAY_*`, `STRIPE_*` |
| Backups | `BACKUP_HOUR`, `BACKUP_KEEP_DAYS` |

Google and Facebook buttons only appear when their keys are set.

## Back-office access

1. Copy `config/equipe.example.json` to `config/equipe.json` (git-ignored) and list members with `ADMIN`, `OPERATOR`, `DESIGNER`, `CASHIER` or `CATALOG_MANAGER`.
2. Run `docker compose run --rm migrate npm run staff -- --fichier`.
3. Each new member receives an e-mail invitation to choose a password.

| Role | Scope |
|---|---|
| Operator | Dashboard; orders: files, production and payments |
| Designer | Orders: files and production, no payments |
| Cashier | Orders: payments and revenue, no production changes |
| Catalogue manager | Products, prices and promotions, no orders |
| Administrator | Everything in the workshop, including team and audit log |

Lost phone and no recovery code left: `docker compose run --rm migrate npm run staff -- --sans-2fa name@example.com`.

## Development workflow

| Command | Purpose |
|---|---|
| `npm run lint` · `npm run typecheck` · `npm test` | Static checks and unit tests (run from the repository root) |
| `npm run e2e` | Playwright journeys against the running stack |
| `npm run db:migrate` | Create a migration from a schema change (development) |
| `npm run db:deploy` · `npm run db:generate` | Apply migrations · regenerate the Prisma client |
| `docker compose exec back-office npm run db:demo` | Demo orders for the dashboard |

Conventions:

- A business rule goes in `packages/backend`, with a unit test; apps only render and call it.
- Storefront text is keyed by its French source; a missing translation is a type error and an unused one fails the tests.
- Back-office forms return a typed state; an action that removes its own row redirects with a short status code shown as a banner.
- Schema changes: write the migration, then check for drift with `npx prisma migrate diff --from-config-datasource --to-schema prisma/schema.prisma --script` (empty migration expected).
- Details: [development guide](docs/DEVELOPPEMENT.md) (French).

## Testing and CI

| Layer | Tool | Covers |
|---|---|---|
| Unit | Vitest — 26 files, 421 tests | Pricing, promotions, delivery, ledger, permissions, passwords, CSV import, catalogue rules, translations |
| End-to-end | Playwright — 23 specs | Real journeys: sign-up, design, multi-workshop checkout, order handling, payouts, disputes, catalogue moderation, roles, storefront speed |
| CI | GitHub Actions (`ci.yml`) | `check` (lint, types, unit), `production-images` (builds and starts the production images), `e2e` (full stack) |

Run end-to-end tests with one worker (`npx playwright test --workers=1`): they share one database.

## Operations

| Task | Command |
|---|---|
| Backup now | `docker compose run --rm --no-deps backup maintenant` |
| Restore (overwrites, asks for confirmation) | `./scripts/backup/restore.sh backups/<date>` |
| Health | `GET /api/health` on each app (checks the database; used by the container health check) |
| Logs | `docker compose logs -f vitrine back-office` (structured, sensitive fields redacted) |

The `backup` service saves the database and files daily to `./backups/<date>/` with SHA-256 checksums and keeps 14 days — copy that folder off the server. Scheduled tasks run inside the back-office: scheduled publications and end of pauses every minute, workshop tax-document deadlines every six hours.

## Status and roadmap

| Area | State |
|---|---|
| Storefront, editor, cart, customer account | Delivered |
| Back-office, CMS, team, audit log | Delivered |
| Marketplace: workshops, split orders, ledger, payouts, disputes, statistics | Delivered (payouts sent by hand from a CSV batch) |
| Catalogue tooling: bulk prices with option surcharges, scheduling, history, review, media library | Delivered |
| Online payment — Notch Pay Mobile Money (lot 6) | Waiting for merchant keys; until then each workshop records cash or off-site payments |
| Production (lot 8): proxy, HTTPS, headers, rate limiting, CI deployment and rollback | To do |
| Media library: manual crop, page images | To do |

The full plan and decision log: [`docs/PLAN.md`](docs/PLAN.md) (French).

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Pages slow or e2e timeouts in development | The apps run in development mode inside the Docker VM; if the VM is short of memory (check swap), give WSL/Docker more memory. The database pool already tolerates short stalls. |
| `Cannot read properties of undefined (reading 'config')` in Vitest | Vitest's on-disk module cache; it is disabled in `vitest.config.ts` — pull the latest version |
| A port is already taken | Change the matching `*_PORT` in `.env`; nothing uses default ports |
| No e-mail arrives | In development every message lands in Mailpit (http://localhost:4314) |

## Project layout

| Folder | Content |
|---|---|
| `apps/vitrine` | Public storefront |
| `apps/back-office` | Workshop and platform administration |
| `packages/backend` | Prisma schema and migrations, business rules, auth, e-mails, files, print PDFs |
| `packages/ui` | Shared theme and components |
| `e2e` | Playwright journeys |
| `scripts/backup` | Backup and restore |
| `docs` | [Plan](docs/PLAN.md), [development guide](docs/DEVELOPPEMENT.md), [photo guidelines](docs/PHOTOS.md) |

---

<sub>Documentation published for reference; the source code is private. © Ultranet Print SUARL — all rights reserved.</sub>
