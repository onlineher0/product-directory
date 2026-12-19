# Product Directory

A product directory of UK retailers for Claude and other AI agents. Search by words, recipient, occasion, interests and price, browse ranked lists by category, and fetch single products. Every record is a compact schema.org Product with price, retailer and a buy link.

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

- A connection to the hosted Product Directory service at https://product-directory-khaki.vercel.app/mcp. Nothing runs on your computer.

## Affiliate links disclosure

Product links are affiliate links through Awin: Product Directory may earn a commission if you buy, at no extra cost to you. Ranking is by relevance, never by commission.

## Data handling

- No accounts and no sign-in.
- The service receives only the search details Claude sends (such as recipient, occasion, interests, budget or search words), never your name, email or conversation.
- Link clicks are logged with time, product, source and a crawler flag only. No IP addresses are stored.
- Awin and retailers may set affiliate cookies when you follow a product link.
- Service providers: Vercel (hosting), Supabase (product catalogue).

## Tools

`search_products`, `list_categories`, `get_list` and `get_product`. Data only, no interface.

## Links

- Website: https://product-directory-khaki.vercel.app
- Connector: https://product-directory-khaki.vercel.app/mcp
- Privacy policy: https://product-directory-khaki.vercel.app/privacy
