# Compare capped Meta Ad Library searches by ad ID

When a global search is capped, don't treat it as the union of country searches. Before ranking which market a competitor is testing, build a small coverage table that says which ad IDs you actually saw and where the data stopped.

1. Keep the advertiser Page ID, date and status filters, country input, observed time, result cap, and whether the search finished, hit the cap, or failed. A failed search is unknown, not zero. Even a finished search describes that query and source, not all competitor ads.
2. Join on the archive ID, keeping a separate observation for each query. For example, if a capped ALL query returns **A, B** and a capped Germany query returns **B, C**, there are three observed IDs, four observations, and one overlap. **C not seen in ALL** describes that page of results; it doesn't establish that C ran only in Germany. Don't add the two counts as distinct ads, compare their capped totals as market sizes, or sum a reach field that covers overlapping viewers.
3. Before briefing a team, rerun the same page and filters as close together as practical. Label at-cap results, and verify any important ad in the official library. Keep creative families and distinct ads separate: one asset or translated headline isn't an ad identifier. If you didn't check a country, leave it unobserved.

A [published operator experiment](https://dev.to/agnes_the_dev_queen/i-ran-the-same-nike-search-on-the-meta-ad-library-three-times-and-got-three-different-answers-6h) reported different ID samples from ALL, Germany and the US for the same page, using a cap of 50 per request. That shows why an audit needs the query log; it does not tell us the advertiser's complete active inventory.

TubeText maintains this guide. The [Meta Ad Library Videos output schema](https://apify.com/tubetext/meta-ad-library-videos/output-schema) describes `country` as the country searched and documents the archive ID. Preserve those fields with your own observation and coverage record. They are not a country-specific reach or budget report. The table above is fictional; TubeText wasn't run or benchmarked for this guide.
