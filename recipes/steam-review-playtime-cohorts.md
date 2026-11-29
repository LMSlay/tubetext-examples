# Segment Steam reviews by hours played when the review was written

For onboarding research, group by playtime **when the player wrote the review**, not by the total hours they have now. Otherwise a 30-minute first impression can be filed as a veteran opinion once that player spends more time in the game.

The [Steam Reviews Scraper output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) lists two optional fields: `playtimeAtReviewHours` and `playtimeTotalHours`. They answer different questions. Do not fill a missing hours-at-review value with lifetime hours or zero.

## A small example

Keep successful rows of type `review` for one `gameId`. Define the buckets before reading the review text. Here “early” means fewer than 2 hours when written, “later” means 2 hours or more, and “unknown” means the field is missing. These thresholds are for this example, not a Steam standard.

| Fictional review | Hours when written | Total hours | Recommends? | Bucket |
|---|---:|---:|---|---|
| A | 0.5 | 43 | No | Early |
| B | 1.8 | 2.5 | Yes | Early |
| C | 12 | 18 | Yes | Later |
| D | Unknown | 50 | No | Unknown |

The export shows 1 of 2 early reviews and 1 of 1 later reviews recommend the game; one row has unknown hours. Grouping by total hours would put **all four** above 2 hours and hide both early reviews. Keep the unknown count visible and use hours, not rounded integers.

When comparing patches, use the same app, review language, purchase and sentiment settings, date-window conventions, sort, and row cap. Use all recommendation types if you plan to calculate a recommendation share. A capped export or most-helpful sort is not a representative sample of players. If you only pulled negative reviews, compare complaint themes instead of reporting a recommendation rate. For a crash theme, [check the surrounding review text](steam-review-crash-keyword-audit.md) before counting it as a software issue.

This is a synthetic walkthrough. No game reviews were pulled, no Actor ran, and the example does not estimate player retention or sales.
