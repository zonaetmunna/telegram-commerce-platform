# How to run

Last checked: 28 Dec 2026 (by reading the code; not run in this check)

## 1. Tools

- Node.js 20+. Check: `node -v`
- pnpm 11: `corepack enable` (uses `packageManager` from `package.json`)
- MongoDB:
  - Docker: `docker run -d --name tgshop-mongo -p 27017:27017 mongo:7`
  - or MongoDB Atlas free M0 (allow your IP in Network Access)
- Telegram account, and a bot made with @BotFather (`/newbot`, copy the token)
- Optional: `cloudflared` for an HTTPS tunnel (to open the Mini App inside Telegram)

## 2. Install

```bash
git clone https://github.com/zonaetmunna/telegram-commerce-platform.git
cd telegram-commerce-platform
pnpm install
```

## 3. Environment

```bash
cp apps/api/.env.example     apps/api/.env
cp apps/admin/.env.example   apps/admin/.env
cp apps/miniapp/.env.example apps/miniapp/.env
```

In `apps/api/.env` set at least:

- `JWT_SECRET` (random string)
- `BOT_TOKEN` (from @BotFather)
- `MONGODB_URI` (keep the default for local Docker Mongo)

The two Vite apps work with the default `VITE_API_URL`.

## 4. Build shared types and seed

```bash
pnpm build:shared
pnpm seed
```

Seed makes the admin (`admin@ecommerce-tg-bot.local` / `admin12345`), 3 categories and 4 demo products with stock.

## 5. Start

```bash
pnpm dev            # everything in parallel
# or one at a time:
pnpm dev:api        # http://localhost:4000/api  (bot starts too, long polling)
pnpm dev:admin      # http://localhost:5174
pnpm dev:miniapp    # http://localhost:5173
```

Check the API: http://localhost:4000/api/health

## 6. Use it

Admin: open http://localhost:5174 and log in with the seed admin.

Mini App in a normal browser (quick UI check): in dev the Mini App mocks the Telegram environment (`apps/miniapp/src/mockEnv.ts`). Set `ALLOW_INSECURE_TELEGRAM_AUTH=true` in `apps/api/.env` and restart the API so the fake initData is accepted. Never use this in production.

Mini App inside Telegram (real flow):

1. Start a tunnel to the Mini App: `cloudflared tunnel --url http://localhost:5173`. It prints a `https://<random>.trycloudflare.com` URL.
2. Put that URL in `apps/api/.env` as `MINIAPP_URL` and restart the API.
3. Optional: in @BotFather, set the bot's Menu Button to the same URL.
4. In Telegram open your bot, send `/start`, tap "Open Shop". The Mini App calls `/api`, which Vite proxies to the API, so one tunnel is enough.

## 7. Payments (TON testnet)

1. Set `TON_API_BASE=https://testnet.toncenter.com/api/v2`, your testnet `TON_WALLET_ADDRESS`, and a `TON_API_KEY` from @tonapibot. Restart the API.
2. Checkout shows an amount, an address and a comment. Pay with the exact comment from a testnet wallet, then tap "I've paid".
3. Without a key: in Admin > Orders set the order to delivered by hand.

## 8. Build

```bash
pnpm typecheck
pnpm build
```

## Troubleshooting

- API exits with "Invalid environment variables": `JWT_SECRET` is empty, or a number var is not a number.
- MongoDB connection refused: Mongo is not running, or `MONGODB_URI` is wrong.
- Mini App shows auth errors in a normal browser: set `ALLOW_INSECURE_TELEGRAM_AUTH=true` (dev only) or open it inside Telegram.
- "Blocked request. This host is not allowed" through the tunnel: `server.allowedHosts` is already `true` in `apps/miniapp/vite.config.ts`; restart the dev server.
- Bot button opens an old URL: quick tunnel URLs change each run. Update `MINIAPP_URL` and restart the API.
- Payment not detected: `TON_API_KEY` missing, wrong network in `TON_API_BASE`, or the comment was not exact.
- `Cannot find module '@ecommerce-tg-bot/shared'`: run `pnpm build:shared`.

More notes: [development.md](development.md) section 19.
