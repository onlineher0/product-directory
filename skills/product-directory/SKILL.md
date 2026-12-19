---
name: product-directory
description: Use when the user wants products from UK retailers by category, shop, budget, recipient, occasion or interest, or needs a large product list for an agent or a data task. Finds real products with Product Directory.
---

# Product Directory

Use the Product Directory tools to find real products from UK partner retailers.

## Which route to use

- **A few products for a person:** use `search_products` with words, recipient, occasion, interests and price.
- **Browse a list:** call `list_categories`, then `get_list` with the group and slug. For full-catalogue lists (categories, shops, budgets, audiences) `get_list` returns a slice of 50 by default (at most 100). Follow `next.args` for the next slice.
- **Bulk data for an agent or a file:** fetch the list's `url` directly. Each URL is a JSON page of up to 3,500 products. Follow `next` until it is null. The index of all lists is https://product-directory-khaki.vercel.app/agent/catalogue/index.json. Do not load whole pages into the conversation: a page of 3,500 products is far too large to read.

## When you show products

- Every buy link is an affiliate link. Say: "We earn a commission on some links." Show the `disclosure` text with any product you recommend.
- Send people to `offers.url`. Do not open or fetch it yourself.
- Prices come from retailers' product feeds and may be out of date. Say so, and tell the person to check the price on the retailer's site. Quote `exportGeneratedAt`, `snapshotAt` or `searchedAt` for how current a list is. If `freshness` starts with STALE, say that the list has not been updated recently.
