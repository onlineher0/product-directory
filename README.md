# Product Directory

A product directory of UK retailers for Claude and other AI agents. Search the live catalogue by words, recipient, occasion, interests and price, browse ready-made lists by category (built from a sample of the catalogue, not all of it), and fetch single products. Every record is a compact schema.org Product with price, retailer and a buy link.

## What it does

1. Ask Claude for products, for example "coffee gifts under £30".
2. Claude searches the Product Directory catalogue of UK retailers and shows real products with prices, retailers and links.
3. Ask follow-ups to narrow down, see details or compare products side by side.

Works in Claude, Claude Code and Cowork. No account or setup needed.

## Install

In Claude Code:

```
/plugin marketplace add onlineher0/product-directory
/plugin install product-directory@product-directory
```

## What this plugin contains

- A skill, product-directory, that tells Claude when to use the tools and how to present results.
- A connection to the hosted Product Directory service at https://product-directory-khaki.vercel.app/mcp. Nothing runs on your computer.

## Lists and how current they are

- **Recipient, occasion and interest lists** are live searches of the catalogue, ordered by fit to the list: 24 products a page, up to 3 pages. Each answer shows when the search ran.
- **Category, shop, budget and audience lists** cover the full catalogue and come from a nightly export. Each list is split into pages of up to 3,500 products, and each answer shows when the export was made.
- **Prices** come from retailers' product feeds and may be out of date. Check the price on the retailer's site.

## Full-catalogue lists for agents

- The list_categories tool returns every list with its product count, page count and the address of its first page.
- The get_list tool returns a slice of a list (50 products by default, up to 100) and says how to get the next slice.
- The audience lists are for her, for him, for kids, for baby, for pets and for anyone. Each product shows its labels and how they were set.
- Products without a price, without a usable image, or with adult content are left out. Each list says how many were left out and why.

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
