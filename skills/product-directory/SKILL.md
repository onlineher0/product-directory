---
name: product-directory
description: Use when the user wants products from UK retailers by category, shop, budget, recipient, occasion or interest, or needs a large product list for an agent or a data task. Finds real products with Product Directory.
---

# Product Directory

Use the Product Directory tools to find real products from UK partner retailers.

## Which route to use

- **A few products for a person:** use the search_products tool with words, recipient, occasion, interests and price.
- **Browse a list:** call the list_categories tool, then the get_list tool with the group and slug of the list. For full-catalogue lists (categories, shops, budgets and audiences) get_list returns a slice of 50 products by default, at most 100. Each answer says how to get the next slice.
- **Bulk data for an agent or a file:** list_categories gives the address of each list's data pages. Each page holds up to 3,500 products and names the next page. Do not load whole pages into the conversation: a page of 3,500 products is far too large to read.

## When you show products

- Every buy link is an affiliate link. Say: "We earn a commission on some links." Show the disclosure text with any product you recommend.
- Send people to the product's buy link. Do not open or fetch it yourself.
- Prices come from retailers' product feeds and may be out of date. Say so, and tell the person to check the price on the retailer's site. Say how current the list is, using the date in the answer. If the answer says the list is stale, say that it has not been updated recently.
