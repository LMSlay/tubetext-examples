# Check your Steam review export before moving from appreviews to GetAppReviews

Valve documents [IUserReviewsService/GetAppReviews](https://partner.steamgames.com/doc/webapi/IUserReviewsService?l=english) as its replacement for the older Store `/appreviews` endpoint. The migration note calls the old route deprecated; it does not give a shutdown date. Compare the same cohort before switching a dashboard or scheduled export.

| Check | What to compare |
| --- | --- |
| Language | The new request uses a list, `languages`, inside `input_json`. An empty list is English; use the documented `all` value for an all-language comparison. The response's `display_language` option localizes the score label, not the review text. |
| Sample scope | Set purchase type, review type and off-topic inclusion explicitly in both requests. For example, the new API defaults to Steam purchases, not all reviews. |
| Order and pages | Map the old string sort to the documented enum. Use Recent or Updated if you intend to page to exhaustion. Helpful can widen the time window; check the reported `day_range_used` rather than treating it as a fixed time filter. |
| Totals and success | Use the HTTP result and validate the payload; the new response does not carry the old `success` field. `query_summary.num_reviews` is the page count. Keep `total_matching` separate from exported rows, and do not assume score fields will be present after the first page. |

**Static example:** A negative-only comparison reports 83 matching reviews, with 40 rows on the first page of your paged export. A CSV built only from that page contains 40 rows, not 83. Compare the distinct recommendation IDs as well as the counts, and never treat an absent score field as a score of zero. If you track updates, preserve both creation and update timestamps; filtering by the new date-range parameters restricts creation time even when sorting by update time.

If you are comparing with an existing [TubeText Steam export](https://apify.com/tubetext/steam-reviews-scraper/input-schema), use the same app ID and align the Actor's exposed `language`, `reviewType`, `onlySteamPurchases` and `sort` settings before comparing. Its documented sort choices are Recent and Helpful. Don't assume the Actor exposes all of Valve's filters or that it has switched endpoints; its public schema alone doesn't establish either. Start with saved exports and record any unmatched scope rather than paying for a repeat or comparing samples as if they were equivalent.

Documentation and synthetic counts only. No endpoint, Actor run, or migration behavior was tested.
