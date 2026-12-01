# Don't turn a missing product row into an out-of-stock alert

When monitoring the same public product variants over time, only report a stock change when you have comparable evidence for that variant. A timeout, blocked detail page, capped sample, or changed listing URL can make a row disappear without showing that the item is out of stock.

## Worked example: three fictional snapshots of the same offer

| Snapshot | Product and variant | Observation | Alert |
| --- | --- | --- | --- |
| 09:00 | Blue, size M, variant 41 | In stock | Baseline only |
| 10:00 | Blue, size M, variant 41 | Detail fetch timed out, no stock row | Stock unknown; collection warning only |
| 11:00 | Blue, size M, variant 41 | Explicitly out of stock | In stock → out of stock, comparing the 09:00 and 11:00 evidence |

The stock changed sometime after 09:00 and no later than 11:00 in this example. The 11:00 capture does not establish the exact time it changed.

Match on the documented stable variant ID and relevant market or seller where available. If only a seller SKU is available, scope it to the correct shop and verify variant identity. Store the requested ID, returned ID, source URL, market, collection time, and either an explicit availability value or an observed error. Keep the last valid observation if an intermediate run fails. An explicit unavailable variant and a retired or redirected page are separate states.

[Apify run status](https://docs.apify.com/api/v2/actor-task-runs-last-get) distinguishes a successful run from a timed-out or failed one. Even a successful run is not proof that each requested variant was seen: check the actual IDs and outputs before updating any baseline. See [listing cards versus SKU snapshots](tiktok-shop-listing-cards-and-sku-snapshots.md) for the capture step. This is a synthetic downstream comparison, not a built-in TubeText alert or an Actor run.
