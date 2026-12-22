# Avoid double-counting Steam reviews at a date-window boundary

When you combine two Steam review exports around a release or patch, the boundary second can be present in both exports. It can also contain several different reviews. Deduplicating by timestamp would lose legitimate rows.

[Valve's GetAppReviews reference](https://partner.steamgames.com/doc/webapi/IUserReviewsService#GetAppReviews) defines both date bounds as inclusive, and both must be supplied. The bounds select **when a review was created**, regardless of whether results are sorted by update time.

## Example: one release second

Suppose you have a verified 1.0 release at 17:00:00 UTC and your analysis counts that second as post-release. These are fictional records:

| Review ID | Created UTC | Before export ending 17:00:00 | After export starting 17:00:00 | Final cohort |
| --- | --- | --- | --- | --- |
| A1 | 16:59:59 | Yes | No | Before |
| A2 | 17:00:00 | Yes | Yes | After |
| A3 | 17:00:00 | Yes | Yes | After |
| A4 | 17:00:01 | No | Yes | After |

The export totals add up to six rows, but there are four unique reviews: one before and three after. For integer Unix seconds, non-overlapping API requests end the first window at the release second minus one and start the second at the release second. If your exports already overlap, combine them using the app ID and native review ID, then assign cohorts by creation time. Keep differing versions as separate observations of the same review, not two reviews.

Use the same filters across windows and follow pagination; a truncated export is a sample. A date without an exact release time does not establish which side a same-day review falls on. Keep those rows separate rather than assuming midnight.

This example uses Valve's documented fields. [TubeText's Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) advertises date filtering; check your actual export for the native review ID and exact creation time before applying this method. Do not merge by username, text or timestamp alone. No Actor was run for this example.
