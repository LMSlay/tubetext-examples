# Set both Steam review date bounds before comparing release windows

I maintain TubeText. This is a static example, not an API or Actor run.

[Valve’s GetAppReviews documentation](https://partner.steamgames.com/doc/webapi/IUserReviewsService) says `date_range_start` is ignored without `date_range_end`, and the reverse also applies. Both are Unix seconds and the documented boundaries are inclusive. `date_range_exclude` reverses the creation-time window rather than filtering by edit time. `day_range` is a different setting for Helpful ordering.

For a follow-up window of July 2–8 UTC, set both ends: July 2 at 00:00:00 UTC through July 8 at 23:59:59 UTC. Do not end at midnight on July 8, or include July 9 at 00:00:00 when the next window starts there. If the release uses studio-local dates instead, convert both from that named timezone before computing Unix seconds.

| Synthetic review | In the July 2–8 UTC creation window? |
| --- | --- |
| Created July 1, edited July 4 | No, even with Updated ordering |
| Created July 2 at midnight | Yes |
| Created July 8 at 23:59:59 | Yes |
| Created July 9 at midnight | No |

Record the date field and exact bounds next to the counts, along with filters, sample size and collection time. A capped or Helpful export still may not cover all reviews in the window. Applying filters to an export cannot restore rows outside the sample. Review text read today also isn't proof that the wording was unchanged since release.

[TubeText Steam Reviews](https://apify.com/tubetext/steam-reviews-scraper/input-schema) documents its own sampling and filter options; don't assume that it accepts Valve's date parameters. If your saved export carries the creation timestamp, filter that field downstream and label the result as a sample. See [the API migration checklist](steam-reviews-api-migration-checklist.md) for matching the other query settings.
