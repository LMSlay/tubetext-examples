# Check the variant in a Google Shopping click URL before comparing prices

Two offers can share a clean Search URL and still open different product variants. If you remove every query parameter before joining your price snapshots, a red mug's lower price can look like a discount on the blue mug.

## Which URL answers which question?

| Feed field | What to use it for |
| --- | --- |
| `link` (or `mobile_link` where applicable) | The landing page for a free listing. Check that the intended variant opens selected. |
| `ads_redirect`, when supplied | The click route for a Shopping ad. Check which variant the user actually reaches after the redirect. |
| `canonical_link` | The URL you suggest for Google's Search index. Keep it separate from the click URL and offer identity. |

See Google's [landing-page link rules](https://support.google.com/merchants/answer/6324416?hl=en) and [Search index link rules](https://support.google.com/merchants/answer/9340054?hl=en). A suggested canonical is not proof of Google's indexing choice or of the actual landing variant.

## Reproduce the mismatch with two sample offers

These are fictional observed URLs and item prices for one market. Both offers point to `https://shop.example/mug` as the suggested canonical.

| Offer | Observed click URL | Selected variant | Item price |
| --- | --- | --- | ---: |
| B | `https://shop.example/mug?color=blue&utm_source=shopping` | Blue | $24 |
| R | `https://shop.example/mug?color=red&utm_source=shopping` | Red | $19 |

A join on the clean URL collapses two offers to one key. If it takes the cheapest row at that key, the blue mug incorrectly looks $5 cheaper. Keeping the observed variant distinct gives two matches: blue $24, red $19.

For your own listings, preserve the offer ID and compare the clicked variant, seller, destination and currency at the same observation time. For a public snapshot, keep the original offer URL as evidence and use a separate comparison key. Ignore tracking parameters only after you know they don't select a variant or change the displayed offer. If the selected variant can't be verified, mark the match unknown instead of substituting the cheapest sibling.

For a related identity check, see [matching by item ID rather than item group](google-merchant-item-group-vs-variant-id.md). [TubeText's idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper/output-schema) documents public offer snapshots; this example doesn't claim access to Google merchant feed fields, verified click landing pages, or checkout totals. The join was checked on the two sample rows only; no live offer or Actor was run.
