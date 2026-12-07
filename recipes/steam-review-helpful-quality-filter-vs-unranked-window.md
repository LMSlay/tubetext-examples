# Don't use Steam's Helpful quality toggle to count all patch feedback

Turning off the review-quality ranking does not turn a Helpful listing into an unranked export. This matters when counting a new bug that players have mentioned but nobody has voted helpful yet.

[Valve's GetAppReviews documentation](https://partner.steamgames.com/doc/webapi/IUserReviewsService#GetAppReviews) says `use_review_quality` applies only to Helpful ordering. With quality ranking off, Helpful orders by weighted helpfulness, and unless `day_range=0`, requires a score of at least 0.5 and at least one helpful vote. Setting `day_range=0` removes those documented thresholds for that mode; it still is Helpful ordering, and a capped slice can still miss low-ranked reviews.

| Fictional review, created in the same patch window | Helpful votes | What to record |
| --- | ---: | --- |
| A: reports a crash | 4 | Could appear in Helpful; rank and coverage are separate |
| B: reports the same crash | 0 | Can be filtered out by Helpful even with quality ranking off |
| C: mentions a different bug | 1 | One vote alone does not guarantee the score cutoff |

To count observed new reports, collect a Recent sample using the documented creation bounds and same app ID, languages, purchase, recommendation and off-topic settings. Record the page limit, whether the window was exhausted, and the collection time. Count unique qualifying review IDs after inspecting context. Keep Helpful as a separate reading list rather than the denominator; neither report establishes the fraction of all players affected.

[TubeText Steam Reviews](https://apify.com/tubetext/steam-reviews-scraper/input-schema) documents separate sorting options. Don't infer that an Actor exposes Valve's quality toggle or calendar bounds by the sort names alone. See also [both native date bounds](steam-review-date-range-needs-both-bounds.md). TubeText Labs maintains that Actor. This is a static example; no live Steam requests or Actor runs were made.
