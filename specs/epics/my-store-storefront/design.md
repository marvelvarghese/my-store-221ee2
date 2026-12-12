# Storefront design

## In one paragraph

The storefront is a Next.js app (`apps/web`) that runs on Cloudflare Workers. Every page is built on the server. Products, collections and the cart all come from one place, `lib/shopify`. When no Shopify store is connected, as now, that place answers from a bundled demo catalogue (`lib/demo`), shaped exactly like Shopify's data. Connecting a store later swaps the data without changing any page. This epic keeps that seam intact: nothing in it may depend on the demo catalogue's quirks.

## What exists today

### The catalogue (`lib/demo/catalogue.ts`)

- Six products: Cloud Tee, Edge Hoodie, Worker Cap, Cache Mug, Bucket Tote and Origin Sticker Pack.
- Options: Cloud Tee has Colour (Black, White) and Size (S, M, L). Edge Hoodie has Size (S to XL). The rest have a single variant.
- Prices are set **per product**. Every variant of a product costs the same.
- Images are SVG files in `public/demo/`, one per product, or one per colour for Cloud Tee. All seven files exist, and an existing test checks the catalogue against them.
- Collections: Apparel and Accessories, which visitors see. Two hidden ones, "featured" and "carousel", decide what the home page shows.

### The pages

| Page | Address | Built from |
|------|---------|-----------|
| Home | `/` | Featured grid (`components/grid/three-items.tsx`) and carousel (`components/carousel.tsx`) |
| All products / a collection | `/search`, `/search/<collection>` | `app/search/…`, the collection list on the left, sort options on the right |
| Product | `/product/<handle>` | Gallery, description, variant picker, add-to-cart button (`components/product/…`) |
| Search results | `/search?q=…` | `app/search/page.tsx`; the search box is in the header (`components/layout/navbar/search.tsx`) |
| Cart | drawer, and `/cart` | `components/cart/…`, `app/cart/page.tsx` |
| Info pages | `/about`, `/shipping-returns` | `app/[page]/page.tsx` |

### How search works

A search splits what was typed into words. A product matches when **every** word appears in its name, description or tags, ignoring case. With no matches, the page says "There are no products that match" and the search term, and shows nothing below it.

### How the cart works

With the demo catalogue, the cart lives in a cookie in the visitor's browser: a list of (variant, quantity) pairs. Nothing is stored on the server. Prices are always looked up from the catalogue, never trusted from the cookie. Unknown or sold-out variants are refused. Adding, changing a quantity and removing all go through server actions in `components/cart/actions.ts`. Setting a quantity to zero removes the line. The existing tests already cover adding, merging, updating and removing.

## What each task changes

- **ST-1 Home & Collections:** mostly verification. Load the home page and both collections, follow every link in the header, footer, grid and carousel, and confirm every image answers. Fix anything broken it finds.
- **ST-2 Product Pages:** the one known gap. The product page shows the product's top price (`priceRange.maxVariantPrice`), not the chosen variant's, so the price cannot follow the picker. ST-2 makes the displayed price follow the selected variant. It also gives at least one product variants with different prices, so the change can be seen (see the open question about this).
- **ST-3 Search:** verification of the search box, the results, the click through to a product, and the "nothing found" message. Possibly a clearer empty state, with a way back to browsing.
- **ST-4 Cart:** verification, from a visitor's point of view, that the drawer and `/cart` page show the right lines, quantities and total after every change. Fix anything that drifts.

## Decisions

1. **The `lib/shopify` seam stays.** Pages read only from `lib/shopify`, never from `lib/demo` directly, so connecting a real store needs no page changes.
2. **The cart stays a cookie** for the demo catalogue. It needs no server storage, works without JavaScript on `/cart`, and is already tested. A connected Shopify store keeps its own cart.
3. **Search stays a simple in-app match.** Six products need no search service.
4. **Collections stay at `/search/<collection>`,** the starter's addresses, rather than moving to new ones.
5. **Checks run against real pages.** Each task's done-when is shown by loading the pages it covers, not only by unit tests.
