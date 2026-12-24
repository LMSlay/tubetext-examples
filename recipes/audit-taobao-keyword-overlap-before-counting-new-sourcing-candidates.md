# Audit overlapping Taobao keyword samples before counting new sourcing candidates

An English-speaking sourcing team may search for one product with several Chinese synonyms. A [December 2026 shopper discussion](https://www.reddit.com/r/taobao/comments/1ylzek9/taobao_chinese_vs_english/) reports more visible listings after changing app language while keeping the Canadian destination. This is a user's observation, not a controlled comparison. App locale, source coverage, destination availability and search vocabulary are different variables.

[TubeText's Taobao/Tmall documentation](https://apify.com/tubetext/taobao-tmall-scraper) describes automatic English-query translation, a bounded public catalogue sample, and global item-ID deduplication before per-input limits. A translated duplicate query may be merged. Buying availability, exact SKU prices and stock are not verified by this search export.

## Keep a query ledger

Use already collected, authorized exports to avoid unnecessary collection charges:

- Record original input, effective Chinese query (`searchedAs`), translation outcome, time, source, filters and requested limit.
- Record the per-input coverage report (`SUMMARY.inputs[]`) and its stop reason. A completed requested sample is not a complete catalogue.
- For a comparison of overlapping samples, use two independently observed samples collected under comparable conditions. A deduplicated multi-keyword delivery may suppress repeat rows or replenish from later candidates. It is suitable for a combined shortlist, but cannot establish independent overlap unless membership of every original sample is preserved.
- Compare exact item IDs as strings, separately labeling whether a title and specification match the intended use. A different listing ID is a distinct listing, not necessarily a different product or supplier.

### Fictional independent samples

Imagine two existing exports with equal settings, contemporaneous timestamps and the following **synthetic** results:

| Original query | Effective query | Delivered item IDs |
| --- | --- | --- |
| bluetooth earbuds | 蓝牙耳机 | 101, 102, 103, 104 |
| 无线耳机 | 无线耳机 | 103, 104, 105, 106 |
| 蓝牙耳机 | 蓝牙耳机 | merged with first query; no independent sample |
| 降噪耳机 | 降噪耳机 | source unavailable; no observed set |

For the first two samples:

- Combined unique listings: 6.
- Observed overlap: 2, or 2/6 = 33.3% of the observed union.
- Incremental listings from the second query: 2.
- If inspection finds 105 is a replacement case and 106 is an earbud set, only 106 is a new relevant candidate for someone sourcing whole earbuds.

Do not treat the merged third query as independent evidence of zero overlap, or the unavailable fourth query as a verified empty catalogue. If the fourth query's source later explicitly returns zero, report the observed zero for that time and scope, not proof the item is unavailable everywhere.

For each accepted candidate, independently verify the required SKU, pack size, seller, destination eligibility and total checkout price before purchase. A language setting or positive free-shipping label cannot certify final import costs.

This is a static example using fictional IDs, not a new collection run, proof of recall against the entire marketplace, or evidence of customs or shipping charges.
