# Risks and open questions

## Open questions (decisions for you)

1. **Should demo variants have different prices?** Today every size and colour of a product costs the same. ST-2's done-when asks that switching variants "updates the price", which can't visibly happen unless some variants cost more or less. My suggestion is to make the larger Edge Hoodie sizes (XL) cost a little more. The alternative is to treat "the price shown is always the selected variant's price" as meeting the done-when, without changing the catalogue. ST-2 needs this answer.

2. **A cart drawer, a cart page, or both?** Both already exist: the drawer slides out from the header, and `/cart` is a full page. The plan keeps both and checks both. Say if you would rather have just one.

3. **What should "nothing found" say?** Today: "There are no products that match "<term>"", with nothing below. ST-3 plans to add a link back to all products. Say if you want different wording or suggestions.

## Risks

| Risk | What would happen | What we do about it |
|------|-------------------|---------------------|
| Fixes that only work for the demo catalogue | Connecting a real Shopify store later breaks a page | Pages read only from `lib/shopify`, never `lib/demo` directly. The variant-price fix in ST-2 reads the variant's own price, which Shopify also provides. |
| The tasks turn out to be mostly done already | A task finishes quickly with few changes | That's expected. Each task still has to show its done-when on real pages, and adds tests that keep it true. |
| The task contracts may differ from the ones on the plan | A task's checks are judged against a contract that says something slightly different | The contracts in `tasks/` were written from the task briefs. When I wrote them I couldn't read the contracts attached to the plan to compare them. Worth comparing before ST-1 starts. |
| Tests live in a separate part of the repo | New tests for ST-1 to ST-4 belong in `tests/web` (the `web-tests` component), but each task's contract names only the web app | If a task needs to add tests there, it says so in its pull request rather than quietly going beyond its contract. |
| Cookie cart edge cases | An old or tampered cookie shows wrong lines | Already handled and tested: unknown variants are dropped, and prices always come from the catalogue. |
| The header and footer menus link to fixed addresses | A renamed collection or page leaves a dead link | ST-1's link walk catches this, and its test keeps catching it. |
