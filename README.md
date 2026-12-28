# Telegram Commerce Platform (TON Digital Store)

A Telegram Mini App shop where customers buy digital goods (gift cards, license keys, accounts, files) and pay in TON. Goods are delivered inside the app as soon as the payment is confirmed on-chain. The project also has a Telegram bot and a web admin panel.

![CI](https://github.com/zonaetmunna/telegram-commerce-platform/actions/workflows/ci.yml/badge.svg)

Working name in the code: `ecommerce-tg-bot` (package scope `@ecommerce-tg-bot/*`). Shop brand in the UI: "Zonaet".

## Purpose

Many small sellers already sell digital goods through Telegram chats by hand. This project turns that into a real shop: customers browse and pay inside Telegram, payment is checked on the TON blockchain, and the item (a code or login) is shown to the buyer right after payment. The owner manages products, stock, orders, users and support tickets in an admin panel.

As a portfolio piece it shows a pnpm monorepo with shared Zod types, a Telegram Mini App (React), Telegram auth (initData check), a grammY bot that runs inside the Express API (webhook in production, polling in dev), and on-chain payment checks.

## What it does

- **Shop inside Telegram**: browse categories and products, add to cart, check out, and view orders, all in a Mini App opened from the bot.
- **TON payments**: each order gets a unique payment comment. The customer pays with a `ton://` link or QR code, and the API checks the TON blockchain (toncenter) for a matching transfer.
- **Instant digital delivery**: every product has a pool of stock items. Buying reserves them, and payment marks them sold and shows their content to the buyer.
- **Telegram bot** (grammY): `/start` opens the shop, sends order and payment updates by DM, and forwards free-text messages to an admin support chat.
- **Admin panel**: dashboard stats, product, category and stock management, orders (confirm, cancel, refund), support tickets, users, and broadcast messages to all users.

## Status

Active (polish list item P2 in the owner's PLAN.md). Not deployed right now (deploy config is ready).

- Works (verified end to end by the owner during development, on TON testnet): catalog, product page, cart, checkout with TON QR and "I've paid" check, orders with content reveal, support tickets, settings; admin login, dashboard, products and stock, categories, orders, users (ban), tickets, broadcast; bot `/start`, `/help`, `/orders`, Open Shop button, DMs for orders and tickets, support relay.
- Automatic payment check needs a `TON_API_KEY`. Without it, mark orders delivered by hand in Admin > Orders.
- `apps/bot/` is an empty folder: the bot lives in `apps/api/src/bot/`.
- `pnpm lint` fails for `api` and `admin`: their lint scripts exist but ESLint is not installed or configured there. Typecheck and build work (that is what CI runs).
- No automated tests.

## Architecture

```mermaid
flowchart LR
  U[Customer in Telegram] -->|/start| BOT[grammY bot]
  BOT -->|Open Shop button| MA[Mini App<br/>React + Vite]
  MA -->|REST + JWT| API[Express API]
  AD[Admin panel<br/>React + Vite] -->|REST + JWT| API
  API --- BOT
  API --> DB[(MongoDB)]
  API -->|verify payment| TON[TON blockchain<br/>toncenter API]
  MA -->|ton:// transfer| TON
```

The bot runs in the same process as the API, so the whole backend is one service. It uses a webhook in production and long polling in local development.

## Key engineering decisions

- **Telegram `initData` is verified on the server.** The API checks the HMAC-SHA256 signature with the bot token (constant-time compare) and rejects data older than 24 hours before it issues a customer JWT (`apps/api/src/utils/telegram.ts`).
- **Payment matching by unique memo.** Each order gets a random `ZONAET-XXXXXXXX` comment. Payment is accepted only when an incoming transfer has that exact comment and at least the required amount (`apps/api/src/services/ton.service.ts`). Checking an order that is already delivered returns it unchanged.
- **Stock reservation with expiry.** Creating an order reserves stock items. If the reservation fails, the order is rolled back. Orders have a 30-minute payment window; a payment check on an expired order cancels it and returns its stock to the pool.
- **One schema, three apps.** Request validation (Zod) and types live in `packages/shared`, so the API, Mini App and admin panel cannot drift apart.
- **Bot notifications never break requests.** Notifications are fire-and-forget with error logging, so a Telegram API failure does not fail an order.

## Tech stack

| Area | Tech |
| --- | --- |
| Mini App | React 18, Vite, TypeScript, `@telegram-apps/sdk-react`, Tailwind CSS, shadcn/ui (Radix), TanStack Query, Zustand, TON Connect UI |
| Admin panel | React 18, Vite, TypeScript, Tailwind CSS, TanStack Query, React Router |
| API | Node.js 20+, Express, Mongoose (MongoDB), Zod, JWT, bcryptjs |
| Bot | grammY (webhook in prod, long polling in dev) |
| Payments | TON: toncenter HTTP API for transaction lookup |
| Shared | `@ecommerce-tg-bot/shared`: Zod schemas and TypeScript types used by all apps |
| Tooling | pnpm workspaces, GitHub Actions, Render, Vercel |

## Folder structure

```
apps/
  api/        Express REST API + in-process grammY bot
    src/bot/        bot commands, webhook/polling setup, notifications
    src/routes/     auth, products, categories, stock, orders, tickets, admin
    src/services/   TON payment check, stock fulfillment
  miniapp/    customer Mini App (shop, cart, checkout, orders, tickets, settings)
  admin/      admin panel (dashboard, products, orders, tickets, users, broadcast)
  bot/        empty (old location of the bot)
packages/
  shared/     @ecommerce-tg-bot/shared: Zod schemas, DTOs, constants (build it first)
docs/         MVP spec, development guide, deploy guide, how to run
render.yaml   Render blueprint for the API
```

## Prerequisites

- Node.js 20+ (`engines`).
- pnpm 11 (`packageManager` is `pnpm@11.7.0`; run `corepack enable`).
- MongoDB (local on 27017, or MongoDB Atlas free M0).
- A Telegram bot token from [@BotFather](https://t.me/BotFather).
- For real payments: a TON wallet and a toncenter API key (use testnet first).
- To open the Mini App inside Telegram from your laptop: an HTTPS tunnel such as `cloudflared`.

## Setup and run

```bash
git clone https://github.com/zonaetmunna/telegram-commerce-platform.git
cd telegram-commerce-platform
pnpm install
cp apps/api/.env.example     apps/api/.env       # set JWT_SECRET, BOT_TOKEN, MONGODB_URI
cp apps/admin/.env.example   apps/admin/.env
cp apps/miniapp/.env.example apps/miniapp/.env
pnpm build:shared            # build the shared package first
pnpm seed                    # demo admin, categories, products, stock
pnpm dev                     # all apps; or dev:api / dev:miniapp / dev:admin
```

Ports: API http://localhost:4000/api, Mini App http://localhost:5173, admin http://localhost:5174.

Admin login after seed: `admin@ecommerce-tg-bot.local` / `admin12345` (change in `apps/api/.env` before seeding).

Full steps, including opening the Mini App in Telegram through a tunnel: [docs/how-to-run.md](docs/how-to-run.md).

## Environment variables

**`apps/api/.env`** (loaded with dotenv, checked with Zod at start):

| Name | Required | What it is | Where to get it | Example |
|---|---|---|---|---|
| `PORT` | no | API port (default 4000) | - | `4000` |
| `NODE_ENV` | no | `development`, `production`, `test` | - | `development` |
| `CORS_ORIGINS` | no | Allowed origins, comma separated | your frontend URLs | `http://localhost:5173,http://localhost:5174` |
| `MONGODB_URI` | no (local default) | MongoDB connection string | local Mongo or Atlas > Connect | `mongodb://127.0.0.1:27017/ecommerce-tg-bot` |
| `JWT_SECRET` | yes | Signs admin and customer tokens | `openssl rand -base64 32` | `change-me-to-a-long-random-string` |
| `JWT_EXPIRES_IN` | no | Token lifetime | - | `7d` |
| `BOT_TOKEN` | yes for Telegram | Bot token; also verifies Mini App initData | @BotFather > /newbot | `123456:ABC...` |
| `ALLOW_INSECURE_TELEGRAM_AUTH` | no | `true` = allow browser testing without Telegram (dev only) | - | `false` |
| `MINIAPP_URL` | yes for the bot button | Public HTTPS URL of the Mini App | tunnel or Vercel URL | `https://your-miniapp-url.example` |
| `ADMIN_CHAT_ID` | no | Chat that gets support messages | send a message to @userinfobot | `123456789` |
| `WEBHOOK_URL` | no | Public API base URL for webhook mode; blank = polling | your API URL | empty |
| `RENDER_EXTERNAL_URL` | no | Set by Render; turns on webhook mode | set by Render | - |
| `BOT_WEBHOOK_SECRET` | prod | Secret Telegram sends with webhook calls | any random string | `change-me-to-a-random-string` |
| `TON_WALLET_ADDRESS` | for payments | Shop wallet | your TON wallet (Tonkeeper etc.) | `EQxxxx...` |
| `TON_API_BASE` | no | toncenter URL (mainnet or testnet) | - | `https://testnet.toncenter.com/api/v2` |
| `TON_API_KEY` | for auto payment check | toncenter key | @tonapibot on Telegram | empty |
| `TON_USD_RATE` | no | Fixed TON price in USD | - | `5` |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ADMIN_NAME` | no | Admin made by `pnpm seed` | pick them | `admin@ecommerce-tg-bot.local`, `admin12345`, `Owner` |

**`apps/admin/.env`** and **`apps/miniapp/.env`** (Vite, build time):

| Name | Required | What it is | Example |
|---|---|---|---|
| `VITE_API_URL` | no (default `http://localhost:4000/api`) | API base URL. In production the Render URL + `/api`. | `http://localhost:4000/api` |

## Tests, lint, build

```bash
pnpm typecheck     # all packages
pnpm build         # all packages
```

CI (`.github/workflows/ci.yml`) runs install, build shared, typecheck and build. No tests yet.

## Deploy

- **Backend (API + bot):** one Render web service defined in [`render.yaml`](render.yaml). Health check at `/api/health`. Render sets `RENDER_EXTERNAL_URL`, which switches the bot to webhook mode.
- **Frontends:** the Mini App and admin panel deploy to Vercel through [`.github/workflows/deploy-frontends.yml`](.github/workflows/deploy-frontends.yml) on pushes to `main` (each app has a `vercel.json`).
- **Database:** MongoDB Atlas.

Step by step: [docs/deploy.md](docs/deploy.md).

## Docs

- [docs/how-to-run.md](docs/how-to-run.md): run it locally and inside Telegram
- [docs/MVP.md](docs/MVP.md): feature spec
- [docs/development.md](docs/development.md): architecture, data model, API reference, TON flow, troubleshooting
- [docs/deploy.md](docs/deploy.md): free deploy (Render, Vercel, Atlas)

---

Built by Md. Zonaet Hossain Munna ([LinkedIn](https://www.linkedin.com/in/md-zonaet-hossain-munna-22b909216/))
