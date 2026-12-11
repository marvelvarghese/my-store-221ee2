# Implementation Plan

## Overview

The storefront is built in four implementation tasks after this planning task (ST-0). Each task is a vertical slice: frontend routes, page components, and the data wiring they depend on. Tasks are ordered to build on each other — Home & Collections first (the foundation), then Product Pages (the detail layer), then Search (cross-cutting discovery), then Cart (purchase intent).

---

## ST-1 — Home & Collections

Build the home page and collection browsing.

**What you'll see:**
- Home page showing featured products and collection grids
- Collection pages listing products in each category
- Navigation between collections and back to home

**Done when:**
- A visitor can load the home page and see featured products
- A visitor can open a collection and see its products
- Every link and image works and loads correctly

**Implementation notes:**
- Home page at `app/page.ts` — render featured products and collections from `lib/demo`
- Collection page at `app/collection/[slug]/page.ts` — filter products by category
- Wire links: home → collection, collection → product (product pages come in ST-2, but links should resolve)

---

## ST-2 — Product Pages

Build the full product detail view.

**What you'll see:**
- Product detail page with images, name, price and description
- Variant selector (size, colour etc.) where the demo catalogue has them
- Add-to-cart button (button only — cart logic comes in ST-4)

**Done when:**
- A visitor can open any product from a collection and see its details
- A visitor can switch between variants and see the price update
- The page loads every image without errors

**Implementation notes:**
- Product page at `app/product/[slug]/page.ts`
- Add-to-cart button is present but non-functional until ST-4
- Images served from static assets — ensure alt text and loading fallback

---

## ST-3 — Search

Add a search bar and search results page.

**What you'll see:**
- Search bar accessible from the header
- Search results page showing matching products
- Empty state when nothing matches

**Done when:**
- A visitor can type in the search bar and see results
- A visitor can click a search result and land on its product page
- A search with no matches shows a clear empty state

**Implementation notes:**
- Search bar in the site header (shared layout)
- Search page at `app/search/page.ts` — query parameter `?q=`
- Server-side filtering on product name and keywords
- Empty state: "No products found for [query]" with a link back to home

---

## ST-4 — Cart

Implement the shopping cart.

**What you'll see:**
- Add to cart adds the item with the selected variant
- Cart drawer or page showing items, quantities and total
- Quantity adjustment and remove-from-cart controls

**Done when:**
- A visitor can add an item to the cart and see it there
- A visitor can change the quantity of an item in the cart
- A visitor can remove an item from the cart
- The total updates correctly when quantities change

**Implementation notes:**
- Cart data in `lib/cart.ts` with Durable Objects backing
- Add-to-cart: POST to a server action or API endpoint
- Cart display: drawer component (for header) or full cart page at `/cart`
- Quantity: +/- buttons with server-side update
- Removal: remove button per line item
- Total: computed server-side from line items
