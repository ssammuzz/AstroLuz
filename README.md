# AstroLuz

Shopify theme for a store that sells a single product, an astronaut-shaped
galaxy projector. It was made for cash-on-delivery sales, with most visitors on
a phone. The store content is in Spanish.

It is a customised copy of **Trade 15.4.1, a theme by Shopify**. Most files in
this repository are Shopify's. The work done for this store is:

| Path | Contents |
| --- | --- |
| `sections/astroglo-*.liquid` | 11 sections: hero, benefits, demo, how it works, what is included, FAQ, trust messages and calls to action |
| `assets/astroglo-phase1.css`, `assets/astroluz.css` | Styles for those sections |
| `templates/index.json`, `templates/product.json` | Home and product page layouts |

Texts and options are section settings, so they can be changed in the Shopify
theme editor without touching code.

## Preview it

Requires [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) and a store.

```bash
shopify theme dev --store your-store.myshopify.com
```

The `main` branch was connected to a Shopify store, so some commits come from
`shopify[bot]`.

## AI assistance

Built with help from AI assistants. `AGENTS.md` and `GEMINI.md` hold the
instructions they used.
