# Build a verified Tmall shortlist from a mixed Taobao search

Use public search results to find candidates, then use the explicit product-detail platform field to decide what belongs on a **Tmall-only** shortlist. A Taobao-branded link, shop name, or missing platform value is not enough to classify an item.

## Keep three states

| Product in a synthetic export | Detail-source `platform` | Tmall-only decision |
| --- | --- | --- |
| A, listing display CNY 39 | `tmall` | Keep as a Tmall candidate. |
| B, listing display CNY 29 | `taobao` | Exclude from the Tmall shortlist. |
| C, listing display CNY 19, detail not available | `null` | Exclude from the verified shortlist; keep it as unknown in the audit sheet. |

The [TubeText Taobao/Tmall output schema](https://apify.com/tubetext/taobao-tmall-scraper/output-schema) documents the three platform states. Keep the product ID, original URL, and any `detailError`. An ordinary search export can return a listing even when details are unavailable. A smaller verified shortlist therefore does not prove the excluded unknowns were non-Tmall.

## Choose whether to keep unknowns for review

- For a **strict export**, use `scrapeDetails: true` and `tmallOnly: true` in the [Actor input](https://apify.com/tubetext/taobao-tmall-scraper/input-schema). The strict filter keeps explicit Tmall matches and excludes unknown platforms.
- For an **audit sheet**, use existing exports with details if you have them, classify the retrieved rows as above, and keep unknowns separate. If you collect another sample, use a bounded candidate list. Sorting and caps operate on retrieved candidates, not the entire marketplace.
- Keep listing price and product-page display price in separate columns. Neither verifies the selected SKU price, stock or checkout total. If price controls matter, the documented min/max filters apply to the listing price in CNY.

If 50 returned products each incur both Product Primary and Product Details, plus one applicable start, the [Apify Free event table](https://apify.com/tubetext/taobao-tmall-scraper/pricing) gives `50 × (0.0025 + 0.003) + 0.00005 = US$0.27505` before shared credits. This assumes the event counts; use the actual charge receipts to reconcile the real run. The examples are synthetic. No marketplace access, SKU verification, or Actor run was tested.
