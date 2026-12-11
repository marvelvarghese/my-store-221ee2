# Risks and Open Questions

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Demo catalogue data model doesn't match what a real Shopify integration needs | Medium | High | Keep the `lib/demo` interface abstract — a real connector swaps in behind the same types. Don't let demo assumptions (flat prices, single image) bake into the page templates. |
| Cart Durable Object migration conflicts with existing DO setup in the web component | Low | High | Verify the existing DO schema and migration path before implementing cart persistence. The web component already declares Durable Objects for its Next.js cache — cart DO must not collide. |
| Search performance degrades as catalogue grows beyond demo size | Low-Medium | Medium | Start with in-memory filter. If needed, add D1 Full-Text Search or a standalone search index as a follow-up. No architectural change needed — the search abstraction is a single function. |
| Image loading failures from static assets | Low | Medium | Every product image renderer must handle loading errors gracefully (fallback placeholder or alt text). Add smoke tests that verify image URLs resolve. |
| Variant data (size, colour) may be absent for some products | Low | Low | Variant selector should be conditional — only render when the product has variants. The demo catalogue has variants on some products; handle the absence gracefully. |

## Open Questions

1. **Cart drawer vs. dedicated page?** A drawer overlay keeps the visitor on the current page. A dedicated `/cart` page is simpler to implement and test. Decision: implement the drawer first (better UX), fall back to a page if the drawer proves complex.

2. **Mobile-first or desktop-first?** The existing web app should already be responsive. Verify the layout works on mobile before releasing each task.

3. **Pagination for collections?** The demo catalogue is small enough that pagination isn't needed. If the catalogue grows, collection pages will need page/limit parameters. Design the collection route to accept `?page=` from the start, even if we don't render pagination controls yet.

4. **Quantity limits in cart?** Should there be a maximum quantity per item? Leave unbounded for now — add limits if abuse or operational issues arise.

5. **Should search be debounced?** For the demo catalogue size, a form submission (no JS debounce) is fine. Add client-side debounce as a UX improvement after the initial implementation.
