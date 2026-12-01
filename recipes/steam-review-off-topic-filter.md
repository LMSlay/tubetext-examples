# Why a Steam review export and the store score can disagree during a review spike

A larger export does not necessarily contradict a smaller Steam score population. First check whether the two include the same off-topic activity, purchase types, languages, and dates.

## Separate ordinary moderation from a scored time period

Valve describes two distinct cases: an individual review can have its visibility reduced and still count toward the score; a period Valve identifies as off-topic review activity can be excluded from the default score. The latter is not a verdict on the text of each review written in that window. Reviews from the period may still be readable in the store. The [Steamworks reviews policy](https://partner.steamgames.com/doc/store/reviews) explains the distinction.

For an audit through Valve's public [GetAppReviews](https://partner.steamgames.com/doc/webapi/IUserReviewsService) documentation, the `filter_offtopic_activity` option defaults to filtering. Setting it to `false` includes off-topic activity. Compare two queries that differ only in this flag: same game, language, purchases, review type, and dates. Record the request and time; if you need row-level differences, use the same Recent order, page both results, and deduplicate by recommendation ID. Do not subtract two arbitrary first pages.

## Static example

You have 100 distinct matched reviews under the filtered query, 80 positive. The same query with the filter off gives 140 distinct matches, 85 positive. Those **80% and about 61%** are rates for different sets. Neither is automatically the exact score a visitor sees, and the 40 extra reviews are not all individually classified as spam. A review about a genuine crash can still be in the affected period.

For competitor research, report both the comparable review cohort and the size of the excluded or additional window. Keep recurring gameplay complaints as evidence with their source; don't silently discard them or label individual authors.

If you already have a [TubeText Steam Reviews export](https://apify.com/tubetext/steam-reviews-scraper), retain its scope and avoid assuming it exposes Valve's off-topic flag. Use a verified matching sample when available. This is a fictional comparison; no live Valve query or Actor run was performed.
