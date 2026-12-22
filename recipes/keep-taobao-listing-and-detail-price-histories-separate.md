# Avoid false price-drop alerts in Taobao and Tmall exports

A daily sourcing watchlist should compare the same type of observed price over time. Filling a missing product-page price with a search-listing price can create an apparent price drop when the product has not changed at all.

## Keep the four price fields separate

The [TubeText Taobao and Tmall scraper output schema](https://apify.com/tubetext/taobao-tmall-scraper/output-schema) documents these nullable CNY values:

- `priceCNY`: search-listing price.
- `promotionPriceCNY`: search-listing promotional price.
- `detailPriceCNY`: product-page price.
- `detailPromotionPriceCNY`: product-page promotional price.

The [public README](https://apify.com/tubetext/taobao-tmall-scraper) includes an October 8, 2026 example with a ¥469 listing price and ¥209 product-page price in a single result. It is a documented historical example, not today's quote. The two prices are not consecutive observations.

## Store one history per price field

Use `itemId`, the price field name, observation time and comparable source/market scope as the history key. Save raw values and the retrieval status. Do not replace null with zero or switch the basis of an alert. When checking the same observed field, calculate percentage change as (new − previous) / previous × 100, only for a positive previous value.

A synthetic watchlist using the sample values illustrates the pitfall:

| Snapshot | Listing price | Product-page price | Interpretation |
|---|---:|---:|---|
| A | 469 | unknown | No detail-price baseline |
| B | 469 | 209 | Listing unchanged; first detail observation |
| C | 469 | 199 | Comparable detail price down ¥10, about 4.8% |
| D | 469 | unknown | Detail comparison unavailable |

A fallback column that takes the detail price if present and otherwise the listing price would report a 55.4% reduction between A and B, with no evidence that either price actually fell. It would also report an artificial increase after C. Keep the last valid detail observation and its timestamp; any later comparison spanning a gap must be labelled as such.

## Avoid alerts based on search visibility

Use fixed, confirmed item identifiers from an initial shortlist where the supported retrieval route permits it. A newly observed row is not necessarily a newly listed product, and a missing item in a capped, filtered or failed retrieval is not proof of removal. Review the available coverage and status signals before interpreting absence.

Only compare prices under consistent conditions. Public display prices do not establish a checkout price, verified SKU price, landed cost or availability. Confirm actionable offers on the relevant source page.

This is a downstream comparison recipe for existing authorized exports. It is not a claim that the Actor implements a persistent monitor, sends alerts, or only charges for changes. The four snapshots above are illustrative; no live runs or purchases were made for this guide.
