# Storefront

The shop a visitor sees: a home page, collections to browse, product pages, search, and a cart.

## Where it starts from

Most of the storefront already exists. The product came up from a commerce starter, and the web app (`apps/web`) already has:

- a home page with a three-product featured grid and a scrolling carousel
- two collections, Apparel and Accessories, at `/search/apparel` and `/search/accessories`
- product pages at `/product/<handle>` with an image gallery and a size/colour picker
- a search box in the header and a results page at `/search?q=...`
- a cart: a slide-out drawer, a full `/cart` page, add/remove and quantity buttons

All of it runs on a bundled demo catalogue of six products until a Shopify store is connected.

So this epic is mostly about **proving each part works for a visitor, end to end, and fixing what doesn't**, rather than building pages from nothing. Each task finishes with checks that load the real pages and confirm what its done-when says.

## Tasks

| Key  | Title                    | What it delivers |
|------|--------------------------|------------------|
| ST-0 | Storefront, written down | These documents and a contract for each task |
| ST-1 | Home & Collections       | Home page and collection browsing, every link and image checked |
| ST-2 | Product Pages            | Product details, with the price following the chosen variant |
| ST-3 | Search                   | Search from the header, results, and a clear "nothing found" |
| ST-4 | Cart                     | Add, change quantity, remove, with a correct running total |

## The documents

- [design.md](design.md): how the storefront works today, and what each task changes
- [implementation-plan.md](implementation-plan.md): the tasks in order, each with its done-when
- [risks-and-open-questions.md](risks-and-open-questions.md): what could go wrong, and the decisions still open
- [IMPLEMENTATION-STATUS.md](IMPLEMENTATION-STATUS.md): where each task stands
