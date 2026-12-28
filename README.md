# Telegram Commerce Platform

What it is: a shop for digital goods (gift cards, software keys, accounts) that runs inside Telegram as a Mini App, with TON crypto payments, a Telegram bot and a web admin panel.

Working name in the code: `ecommerce-tg-bot` (package scope `@ecommerce-tg-bot/*`). Shop brand in the UI: "Zonaet".

## Purpose

Many small sellers already sell digital goods through Telegram chats by hand. This project turns that into a real shop: customers browse and pay inside Telegram, payment is checked on the TON blockchain, and the item (a code or login) is shown to the buyer right after payment. The owner manages products, stock, orders, users and support tickets in an admin panel.

As a portfolio piece it shows a pnpm monorepo with shared Zod types, a Telegram Mini App (React), Telegram auth (initData check), a grammY bot that runs inside the Express API (webhook in production, polling in dev), and on-chain payment checks.

## Status

Active (polish list item P2 in the owner's PLAN.md). Not deployed right now (deploy config is ready).

- Works (verified end to end by the owner during development, on TON testnet): catalog, product page, cart, checkout with TON QR and "I've paid" check, orders with content reveal, support tickets, settings; admin login, dashboard, products and stock, categories, orders, users (ban), tickets, broadcast; bot `/start`, `/help`, `/orders`, Open Shop button, DMs for orders and tickets, support relay.
- Automatic payment check needs a `TON_API_KEY`. Without it, mark orders delivered by hand in Admin > Orders.
- `apps/bot/` is an empty folder: the bot lives in `apps/api/src/bot/`.
- `pnpm lint` fails for `api` and `admin`: their lint scripts exist but ESLint is not installed or configured there. Typecheck and build work (that is what CI runs).
- No automated tests.

## Stack

- `apps/miniapp`: React, Vite, `@telegram-apps/sdk-react`, Tailwind CSS, shadcn/ui
- `apps/admin`: React, Vite, Tailwind CSS, TanStack Query
- `apps/api`: Node.js, Express, TypeScript, MongoDB (Mongoose), Zod, JWT, grammY (bot), toncenter API
- `packages/shared`: Zod schemas and TypeScript types used by all apps
- Deploy: Render (API + bot), Vercel (two frontends), MongoDB Atlas

## Folder structure

```
apps/
  api/        REST API + Telegram bot (src/bot), Mongo models, seed script
  miniapp/    customer Mini App (opens inside Telegram)
  admin/      admin panel (browser)
  bot/        empty (old location of the bot)
packages/
  shared/     @ecommerce-tg-bot/shared: Zod schemas + types (build it first)
docs/         MVP spec, development guide, deploy guide, how to run
render.yaml   Render blueprint for the API
```

## Prerequisites

- Node.js 20+ (`engines`).
- pnpm 11 (`packageManager` is `pnpm@11.7.0`; run `corepack enable`).
- MongoDB (local on 27017, or MongoDB Atlas free M0).
- A Telegram bot token from @BotFather.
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

Backend (API + bot) on Render with `render.yaml`, the two frontends on Vercel (each app has a `vercel.json`; `.github/workflows/deploy-frontends.yml` deploys them on push to `main`), database on MongoDB Atlas. Step by step: [docs/deploy.md](docs/deploy.md).

## Docs

- [docs/how-to-run.md](docs/how-to-run.md): run it locally and inside Telegram
- [docs/MVP.md](docs/MVP.md): feature spec
- [docs/development.md](docs/development.md): architecture, data model, API reference, TON flow, troubleshooting
- [docs/deploy.md](docs/deploy.md): free deploy (Render, Vercel, Atlas)
