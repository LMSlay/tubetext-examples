# Keep gift cards out of a physical-product audit

A collection that yields one gift-card link might also contain ordinary products. It isn't evidence that there are no eligible product pages or that the store has no review or upsell widget.

1. Decide which product classes count before sampling. If this is an audit of physical products, report gift cards separately. Do not automatically treat other non-gift-card items as physical goods.
2. For an authorized merchant export, use Shopify Admin's [product `isGiftCard` field](https://shopify.dev/docs/api/admin-graphql/latest/objects/Product#field-Product.fields.isGiftCard). Shopify also documents an [`is_gift_card` product filter](https://shopify.dev/docs/api/admin-graphql/latest/queries/products). Public reviewers should record what the public product page establishes, not claim access to an Admin flag or rely only on a URL containing “gift”.
3. Retain the exact product URL, type evidence, collection source and audit timestamp. Keep unknown types separate. Where a public collection shows only ineligible links, try an ordinary product through visible site navigation; if you cannot confirm one, mark the store **not assessed**, not **widget absent**.
4. Report how many eligible pages were inspected, how many had positive evidence, and how many stores were not assessed. A result applies to the sampled pages, not every product in a catalog.

**Synthetic example:** Three stores are in scope. Store A exposes only a gift card in the checked collection, so it is not assessed. Store B has an inspected shoe page with a visible widget. Store C has an inspected jacket page without a visible widget. Report **1 of 2 eligible pages had the widget; 1 of 3 stores was not assessed**. Do not report “1 of 3 stores uses this app” from these observations.

If the goal is price comparisons instead, start with the identified ordinary product. [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) reads public idealo offer snapshots from supported markets; it does not enumerate Shopify collections, read an Admin gift-card flag, or detect widgets. Check that the offers refer to the intended product before comparing totals.

This is a static checklist and a synthetic example, not an Actor run or live store audit.
