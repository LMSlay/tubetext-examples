# Do not use Google Merchant Center's item group ID as a variant price key

A product family can have multiple prices because sizes, colors or other options differ. [Google Merchant Center's item group guidance](https://support.google.com/merchants/answer/6324507?hl=en) uses one stable `item_group_id` to group variants but a different `id` for each submitted variant. If a report keeps the cheapest row per group, it can attribute one option's price to another.

| Fictional feed row | Group | Variant | Price | Availability |
| --- | --- | --- | ---: | --- |
| TEE-NAVY-S | TEE | Navy / S | $22 | In stock |
| TEE-NAVY-L | TEE | Navy / L | $28 | In stock |
| TEE-WHITE-L | TEE | White / L | $24 | Out of stock |

**Example:** Compare navy / L against the $28 row. The $22 row is a different size, and the $24 row is neither the requested color nor in stock. If a group-level chart shows “from $22,” label it as a family minimum rather than the price of every option.

1. In your own feed, use the variant ID to match a row and keep the group ID as a separate field. When pulling data across stores or markets, preserve the seller, market, currency and capture time instead of treating seller IDs as globally unique.
2. Follow the variant's landing-page link. Confirm the shown color, size, price and stock match the feed record without silently substituting the default variant. Google recommends a variant-specific URL, which can be a path or a query string.
3. In a public Shopping snapshot, do not invent a merchant's internal IDs. If the selected option cannot be verified from the visible listing and seller page, label it unknown and leave it out of exact-variant comparisons.

For bulk offers with different pack sizes, [compare the pack and unit price separately](google-merchant-multipack-vs-unit-price.md). Synthetic example only; no merchant account, live price or Actor run was used.