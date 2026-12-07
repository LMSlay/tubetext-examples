# Pick the latest offer observation before filtering for stock

A price tracker can accidentally bring back a stale offer. If it discards unavailable rows before finding the latest observation, an older in-stock row becomes the apparent current state. Keep the history, but select the latest observation first.

## A three-row example

These are synthetic rows. Assume one marketplace, store, condition and currency, and a separately verified key for each SKU.

| SKU | Observed at | Availability | Price |
| --- | --- | --- | ---: |
| A | 09:00 | available | $24 |
| A | 10:00 | unavailable | not recorded |
| B | 10:00 | available | $35 |

Filtering to available first makes A's old $24 observation eligible. The resulting $59 total looks like a complete two-item basket but shouldn't be shown as current. Pick each SKU's latest row first: B remains eligible at $35, and A makes the basket incomplete.

```sql
WITH ranked AS (
  SELECT *,
         ROW_NUMBER() OVER (
           PARTITION BY offer_key
           ORDER BY observed_at DESC, observation_id DESC
         ) AS rn
  FROM offer_observations
)
SELECT offer_key, price_minor
FROM ranked
WHERE rn = 1 AND availability = 'available'
  AND price_minor IS NOT NULL;
```

Use a stable offer key that includes the marketplace, exact variant and seller or store as appropriate. Use a deterministic tie-breaker agreed for your feed. Preserve unmatched requested items in a separate coverage report. If the latest attempt failed or didn't report availability, mark that state unknown and keep any prior price explicitly historical; an unobserved item is neither verified available nor verified out of stock. Apply a freshness limit separately.

[PostgreSQL's window calculation reference](https://www.postgresql.org/docs/current/tutorial-window.html) explains why a filter in the inner query changes what the window sees. Put the availability filter outside the ranking. [TubeText's Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper) documents availability when optional product details are requested; it does not reconcile your history or guarantee checkout stock. Keep the raw wording and normalize only evidence you have.

Both ranking orders were checked on equivalent in-memory SQLite queries with the fictional fixture. No storefront or Actor run was tested. TubeText Labs maintains the Actor.
