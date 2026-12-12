# Implementation plan

Four tasks follow this one, in order. Each starts from the storefront as it already is (see [design.md](design.md)). Each proves its done-when on the real pages, fixes what it finds, and adds tests so the behaviour stays fixed. Each is one branch and one pull request.

---

## ST-1: Home & Collections

A home page with featured products and curated collections to browse from.

**What you'll see:** the home page showing featured products and collection grids, collection pages listing the products in each category, and navigation between collections and back to home.

**Done when:**
- A visitor can load the home page and see featured products
- A visitor can open a collection and see its products
- Every link and image works and loads correctly

**How:**
- Load `/`, `/search`, `/search/apparel` and `/search/accessories`. Confirm the featured grid and carousel show the products their hidden collections list.
- Follow every link on those pages (header menu, footer menu, grid tiles, carousel, collection list), and confirm each one answers. This includes `/about` and `/shipping-returns`.
- Request every product image and confirm each one loads.
- Fix any broken link or image. Add a test that walks the links and images so a future change can't break them quietly.

---

## ST-2: Product Pages

See full product details, images, variants and pricing.

**What you'll see:** a product page with images, name, price and description, a variant picker (size, colour and so on) where the demo catalogue has them, and an add-to-cart button.

**Done when:**
- A visitor can open any product from a collection and see its details
- A visitor can switch between variants and see the price update
- The page loads every image without errors

**How:**
- Make the displayed price follow the selected variant. Today it shows the product's top price whatever is picked.
- Give at least one product variants with different prices (for example, a larger hoodie size costs more), so the price change is visible. This changes the demo catalogue, so it waits on the open question in [risks-and-open-questions.md](risks-and-open-questions.md).
- Open all six products from their collections. Check the name, price, description and images, and that the add-to-cart button is there.
- For Cloud Tee, confirm that picking a colour shows that colour's image.

---

## ST-3: Search

Find products by name or keyword.

**What you'll see:** a search box in the header, a results page showing matching products, and a clear message when nothing matches.

**Done when:**
- A visitor can type in the search bar and see results
- A visitor can click a search result and land on its product page
- A search with no matches shows a clear empty state

**How:**
- Search by a product name ("hoodie"), a keyword from a description ("cotton"), and a tag ("stickers"). Confirm the right products come back.
- Click a result and confirm it opens that product's page.
- Search for something absent. Confirm the "no products match" message shows, and add a link back to all products if it has none.
- Check the search box from a page other than home, and on a narrow (phone-sized) screen.

---

## ST-4: Cart

Add items to your cart, adjust quantities and see the running total.

**What you'll see:** add to cart adding the item with the selected variant, a cart drawer and page showing items, quantities and total, and controls to change quantities and remove items.

**Done when:**
- A visitor can add an item to the cart and see it there
- A visitor can change the quantity of an item in the cart
- A visitor can remove an item from the cart
- The total updates correctly when quantities change

**How:**
- From a product page, pick a variant (for example, Cloud Tee, White, M) and add it. Confirm the drawer and `/cart` show that exact variant.
- Raise and lower the quantity. Confirm the line price and the total change by the right amount each time. Lowering to zero removes the line.
- Remove a line with its remove button. Confirm it is gone and the total is recalculated.
- Add the same variant twice and confirm it becomes one line with quantity 2, not two lines.
- If ST-2 introduced differently priced variants, confirm the cart charges each variant's own price.
