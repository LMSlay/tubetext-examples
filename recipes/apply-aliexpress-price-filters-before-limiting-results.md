# Apply AliExpress price filters before capping search results

Filtering a spreadsheet after fetching the first page only answers “which of these rows fit?” It doesn't show whether a higher page would have returned an in-budget product.

## Set the scope before you fetch

For an in-budget shortlist, set the supported price filters in the [TubeText AliExpress Search input](https://apify.com/tubetext/aliexpress-search-scraper/input-schema) along with ship-to country, currency, result order, and the per-keyword cap. For example, this is an unrun input illustration:

```json
{
  "keywords": ["yoga mat"],
  "shipTo": "US",
  "currency": "USD",
  "minPrice": 12,
  "maxPrice": 30,
  "sortBy": "best_match",
  "maxItemsPerKeyword": 20
}
```

The price inputs are integers in the selected currency, not cents. Use the actual query and destination for the purchasing decision. Keep currency, destination, ordering, and the treatment of sponsored results or first-time-buyer prices consistent when comparing captures. Verify the actual variant and checkout price separately; a search listing's price is not a guarantee of the total or stock.

## Report what the search covered

- **Cap reached or only one page examined:** report the matching rows found in that scope. Don't call it the complete market. Increasing the cap can increase the number of chargeable results; check [current pricing](https://apify.com/tubetext/aliexpress-search-scraper/pricing) before rerunning.
- **No rows:** distinguish a successful query that returned no matches in its scope from an incomplete query or source failure. Don't turn an error into zero.
- **Unsupported category or enrichment:** if those fields aren't available on this input, report that limitation. Any downstream filter applies only to rows already retrieved.

| Synthetic case | What it tells you |
| --- | --- |
| Ranked list prices 48, 37, 19, 24 USD; first two kept, then 12–30 filter | Empty among the first two, not proof of no matches. |
| Same list filtered to 12–30 USD before retaining two | The synthetic shortlist contains 19 and 24 USD. |
| Same numerical bounds after switching USD to EUR | A different query, not a directly comparable price band. |
| Upstream timed out | Coverage unknown; not a confirmed empty result. |

These cases illustrate the difference between query filtering and filtering a retrieved page. They do not verify marketplace ranking, filtering internals, or a live Actor run.
