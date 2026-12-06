# Verify a price citation after Markdown changes its formatting

A price can be supported even when a literal text search fails. For example, an answer might contain `**€174,98** [offer A]` while its linked source stores `174.98` and `EUR` separately. The inverse also happens: the number appears in another seller's row but does not support the answer.

## Keep the citation and the price separate

1. Parse the visible Markdown link label or emphasis as text, but save its target separately. For a numbered citation, resolve it to the supplied source record; do not guess its destination from the amount.
2. Match the selected variant, seller, market, condition and price basis (item, delivered total, or another explicitly labeled amount) to that cited record. Keep the observation time, original display text and source URL. If the citation lands on a page with several offers, require a row-level match.
3. Parse the value using the source locale and an explicit currency. Compare decimal amounts in the same currency, not formatted strings or binary floats. Do not guess the currency from a bare symbol, convert currencies implicitly, or search unrelated rows to rescue the claim.

## Static regression fixture

Offer A is a new black 256 GB variant from Shop North on the German market. Its item price is EUR 174.98 and delivered total is EUR 179.97. Offer B is the blue variant from the same shop at EUR 174.98. No real products, prices or runs are represented.

| Visible answer and resolved citation | Expected result |
| --- | --- |
| Black, Shop North, item price **€174,98**, cited to A | Supported: same amount, currency and exact offer |
| Black, Shop North, item price €174,98, cited to B | Wrong variant, even though the amount matches |
| Black, Shop North, delivered at €174,98, cited to A | Wrong basis: A's delivered total is €179,97 |
| Black, Shop North, item price €174,89, cited to A | Wrong amount |
| Black, item price €174,98, citation does not resolve | No usable evidence; do not mark a price mismatch |

[CommonMark](https://spec.commonmark.org/0.31.2/#emphasis-and-strong-emphasis) explains emphasis and link syntax. [Schema.org's price guidance](https://schema.org/price) shows why structured prices can carry the decimal amount and currency in separate fields.

Maintained by the author of the [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper). It documents shop-offer rows with item price and total including shipping. Those rows are one possible input to this check, not a substitute for verifying the claim's citation or confirming a checkout price. No Actor was run for this example.
