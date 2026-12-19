# Product Directory

A product directory of UK retailers for Claude and other AI agents. Search the live catalogue by words, recipient, occasion, interests and price, browse ready-made lists, and fetch single products. Every record is a compact schema.org Product with price, retailer and a buy link.

## What it does

1. Ask Claude for products, for example "coffee gifts under £30".
2. Claude searches the Product Directory catalogue of UK retailers and shows real products with prices, retailers and links.
3. Ask follow-ups to narrow down or see a product's details.

Works in Claude, Claude Code and Cowork. No account or setup needed.

## Install

In Claude Code:

```
/plugin marketplace add onlineher0/product-directory
/plugin install product-directory@product-directory
```

## What this plugin contains

- `skills/product-directory/SKILL.md`: instructions telling Claude when to use the tools and how to present results.
- A connection to the hosted Product Directory service at https://product-directory-khaki.vercel.app/mcp. Nothing runs on your computer.

## Lists and how current they are

- **Recipient, occasion and interest lists** are live searches of the catalogue, ordered by fit to the list: 24 products a page, up to 3 pages. They have no fixed product count, and each answer shows when the search ran (`searchedAt`).
- **Budget and retailer-category lists** are a dated snapshot of the catalogue, taken when the service was last deployed, with product counts. Prices and stock may have changed since; each result shows the snapshot date.
- **Prices** come from retailers' product feeds and may be out of date. Each product shows when its feed price was last read (`feedUpdatedAt`) where that is known. Check the price on the retailer's site.
- **Static files for agents** at https://product-directory-khaki.vercel.app/agent/index.json (and the sitemap) are the same deploy-time snapshot: up to about 48 products for each recipient, occasion or interest, not the whole catalogue.

## Agent JSON endpoints (full catalogue)

- **Index:** https://product-directory-khaki.vercel.app/agent/catalogue/index.json lists every full-catalogue list with its product count, page count and first-page URL, and says how many source products were left out and why.
- **Pages:** `/agent/catalogue/<group>/<slug>/<page>.json`, where group is `categories` (the catalogue's own categories), `shops` (products with no category, one list per shop), `budgets` (GBP price bands) or `audiences` (for-her, for-him, for-kids, for-baby and for-pets where the product has that label, and for-anyone for every other product; each product lists its labels and how they were set). Each page is a schema.org ItemList of up to 3,500 products in the same format as the other list files.
- **Paging:** each page has `total`, `page`, `pages`, `next` and `prev`. Follow `next` until it is null. Products are in catalogue id order, so a page holds the same products until the next nightly export.
- **Freshness:** the pages come from a nightly export of the catalogue (`exportGeneratedAt`). If the export is more than 36 hours old, `freshness` starts with STALE. Prices come from retailers' feeds (`feedUpdatedAt`) and may be out of date.
- **In the MCP server:** `list_categories` gives each list's `url`; `get_list` returns a small slice (50 by default, up to 100) of the same JSON page, with `next` as both tool arguments and a page URL.

## Affiliate links disclosure

Product links are affiliate links through Awin. We earn a commission on some links, at no extra cost to you. Our ranking does not use commission: results are not ordered by what partners pay.

## Data handling

- No accounts and no sign-in.
- The service receives only the search details Claude sends (such as recipient, occasion, interests, budget or search words). It does not receive your conversation. Search words are free text and the service does not ask for your name, email address or postal address, so please do not put personal details in a search.
- Searches are not saved to a database or file. To answer repeat searches faster, recent search details and results stay in server memory. After 6 hours an entry is no longer used; it is deleted at the next search or when the server shuts down, whichever comes first.
- The click record holds only the time, product, source and a crawler flag. It holds no IP address or other personal data.
- The service runs on Vercel, which processes your IP address to deliver each request. Vercel's request logs record details such as your IP address, the address requested, the time and your browser's user agent, for a limited period set by our hosting plan.
- Awin and retailers may set affiliate cookies when you follow a product link.
- Service providers: Vercel (hosting and request logs), Supabase (product catalogue search).

## Tools

`search_products`, `list_categories`, `get_list` and `get_product`. Data only, no interface.

## Support

- Report a problem or ask a question: https://github.com/onlineher0/product-directory/issues

## Links

- Documentation: https://github.com/onlineher0/product-directory#readme
- Source repository: https://github.com/onlineher0/product-directory
- Website: https://product-directory-khaki.vercel.app
- Connector: https://product-directory-khaki.vercel.app/mcp
- Privacy policy: https://product-directory-khaki.vercel.app/privacy
