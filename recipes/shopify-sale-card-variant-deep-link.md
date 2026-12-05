# Check that a Shopify sale card links to the color on sale

If only one color is discounted, verify the **current price, compare-at price, availability, and destination for the same variant**. [Shopify's product-level fields](https://shopify.dev/docs/api/liquid/objects/product) can return minimum prices across variants. Those fields don't tell you which color produced a particular value.

## Example: one available color is on sale

| Color | Variant ID | Current | Compare-at | Available |
| --- | --- | --- | --- | --- |
| Gray | 101 | $18 | — | Yes |
| Blue | 102 | $24 | $30 | Yes |
| Red | 103 | $16 | $26 | No |

If the sale list is for available options only, show **Blue, $24 instead of $30 (20% off)**. Don't combine Red's $16 with Blue's $30, or use Gray's lower regular price to decide whether Blue is discounted. Use the shop's policy to decide whether to show a sold-out sale separately. A displayed compare-at price is a storefront reference, not proof of what anyone previously paid.

Then open the card's destination and verify it opens Blue, not the default Gray. Shopify [documents product variant deep links](https://shopify.dev/docs/storefronts/themes/product-merchandising/variants) such as `/products/example?variant=102`. Check the selected color and rendered prices in the same currency and market. If the URL drops the parameter, the theme shows a different option, or the deal no longer appears, flag it for review instead of claiming the card is correct.

[TubeText's idealo offer scraper](https://apify.com/tubetext/idealo-price-scraper) captures public seller price observations, not Shopify theme state, live stock at checkout, or customer order data. This table and URL are synthetic; no theme, checkout or Actor was used.
