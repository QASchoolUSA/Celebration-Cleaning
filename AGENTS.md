# AGENTS.md

## Cursor Cloud specific instructions

This repository is a single self-contained **Next.js 16 / React 19** marketing website ("Celebration Cleaning") managed with **pnpm**. There is no database — SEO data lives statically in `src/data/seo-data.ts`. Contact form submissions are forwarded to **Booking Broom** via `POST /api/bookings`.

Deployed to **Cloudflare Workers** via `@opennextjs/cloudflare`.

| Field | Value |
|---|---|
| Domain | `https://celebrationcleaning.com` |
| Booking Broom slug | `celebration` |
| Worker name | `celebration-cleaning` |

### Services

| Service | Command | Port | Notes |
|---|---|---|---|
| Next.js web app | `pnpm dev` | 3000 | Dev server uses Turbopack. |

Scripts: `dev`, `build` (OpenNext), `build:next`, `deploy`, `preview`, `start`, `lint`, `test`.

### Environment variables

Copy `.env.example` to `.env.local` and set:

| Variable | Purpose |
|---|---|
| `BOOKING_BROOM_URL` | Optional; defaults to `https://app.bookingbroom.com` (set only for local BB) |
| `BOOKING_BROOM_API_KEY` | Per-site API key for slug `celebration` |
| `BOOKING_BROOM_SITE_SLUG` | Not needed; hardcoded to `celebration` |
| `NEXT_PUBLIC_SITE_URL` | Production: `https://celebrationcleaning.com` |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | Optional outbox escalate (Worker secrets in prod) |

Without `BOOKING_BROOM_API_KEY`, the contact form API returns 503.

### Deploy notes

1. Domain is at Dynadot. If WHOIS shows `clientHold`, clear the hold in Dynadot before DNS will resolve.
2. Point nameservers to Cloudflare (or attach the zone), then attach custom domain `celebrationcleaning.com` to Worker `celebration-cleaning`.
3. Set Worker secret `BOOKING_BROOM_API_KEY`. Optional: create KV `BOOKING_OUTBOX_CELEBRATION`, bind as `BOOKING_OUTBOX` in `wrangler.jsonc`, then enable cron soft-fallback.
4. Deploy: `pnpm deploy` (requires `wrangler login` or `CLOUDFLARE_API_TOKEN`).

### Non-obvious notes

- `pnpm lint` currently reports pre-existing errors (mostly `react/no-unescaped-entities` and a few unused-var warnings) in the committed source. These are not environment problems — do not treat a non-zero lint exit as a setup failure, and do not "fix" them unless the task asks.
- `pnpm build` (OpenNext) / `pnpm build:next` generates ~149 static pages (14 cities × 9 services plus marketing pages) via `generateStaticParams`.
- The quote/booking widget (`src/components/BookingWidget.tsx`) posts to `/api/bookings`, which forwards to Booking Broom. Clients can request a quote or book immediately; pay after the cleaning.
