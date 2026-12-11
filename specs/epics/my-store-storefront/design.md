# Storefront Design

## Overview

The storefront is the public-facing surface of My Store. It renders product catalogues, lets visitors browse by collection, view product details, search, and manage a shopping cart. Until a Shopify store is connected, all data comes from the bundled demo catalogue (`lib/demo`).

## Components

```
apps/web/
  app/
    page.ts             -- Home page (featured products, collections)
    collection/         -- Collection listing pages
    product/            -- Product detail pages
    search/             -- Search results
    cart/               -- Cart drawer and data
  lib/demo/             -- Bundled demo catalogue (products, images)
  lib/cart.ts           -- Cart logic (add, remove, update, totals)
```

## Page Inventory

### Home Page
- Route: `/`
- Shows featured products (grid)
- Shows curated collections (grid)
- Links to individual collection pages and product pages

### Collection Pages
- Route: `/collection/[slug]`
- Lists products in the category
- Links to individual product pages
- Navigation back to home

### Product Pages
- Route: `/product/[slug]`
- Full product details: images, name, price, description
- Variant selector (where applicable): size, colour
- Add-to-cart button
- Image loading with error handling

### Search
- Search bar in the header (persistent, all pages)
- Route: `/search?q=...`
- Results page with matching products
- Empty state when nothing matches
- Click-through to product pages

### Cart
- Cart drawer or dedicated page
- Lists items with variants, quantities, per-item price
- Quantity adjustment controls (+/-)
- Remove item controls
- Running total

## Data Flow

```
Browser  -->  Next.js (Cloudflare Workers)
                 |
                 v
           lib/demo (catalogue data, in-process)
           lib/cart.ts (cart state, Durable Objects)
```

- All rendering is server-side (Next.js SSR)
- Cart state persists via Durable Objects (session-scoped)
- Product images are served as static assets

## Key Decisions

1. **Demo catalogue bundled in-app.** No external product data service needed for launch. A future Shopify integration replaces `lib/demo` behind the same interface.

2. **Cart via Durable Objects, not localStorage.** The cart survives page reloads and works without JavaScript (if the cart page is SSR). The Durable Object binding is already provisioned by the web component's infrastructure.

3. **Search is server-side.** No external search service. For the demo catalogue size, a simple in-memory filter by name and keyword is sufficient. If performance becomes an issue, Full-Text Search in D1 or a standalone search index can be added later.

4. **No authentication for browsing.** The storefront is fully public. Cart is session-scoped. Checkout is out of scope for this epic.

5. **Next.js App Router.** The existing project uses the App Router (`app/` directory). All new pages follow the same conventions.
