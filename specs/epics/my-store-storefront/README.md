# Storefront

The public-facing shop: browse products, see details, search, and manage a cart. This epic builds the full storefront experience on top of the existing web app (Next.js on Cloudflare Workers).

## Status

Planning complete. Tasks defined and sequenced for implementation.

## Tasks

| Key  | Title                    | Status |
|------|--------------------------|--------|
| ST-0 | Storefront, written down | Planning done |
| ST-1 | Home & Collections       | Not started |
| ST-2 | Product Pages            | Not started |
| ST-3 | Search                   | Not started |
| ST-4 | Cart                     | Not started |

## Architecture

The storefront lives in `apps/web/` as a Next.js app deployed to Cloudflare Workers + Static Assets. It uses a bundled demo catalogue (`lib/demo`). All pages are server-rendered. The cart state lives in the session (Durable Objects backing).

See [design.md](design.md) for the full architecture and [implementation-plan.md](implementation-plan.md) for the delivery sequence.
