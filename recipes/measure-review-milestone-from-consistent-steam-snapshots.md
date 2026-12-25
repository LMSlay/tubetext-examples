# Measure time to 500 Steam reviews without inventing a historical crossing date

A game might reach 500 reviews well before it reaches a high positive-review percentage. A weekly discovery list and an actual time-to-review-volume measure therefore answer different questions. A recent [public discussion](https://www.reddit.com/r/Games/comments/1yq9zfm/comment/19uhapp0274zp/) illustrates the distinction: a reader wanted a volume milestone to identify older games finding an audience, while the project author offered interim data about the high-rating milestone.

## Define the scope before collecting observations

Keep a record for each game with:

- Stable Steam App ID, separate release date and the source of that date.
- Capture timestamp in UTC, success status, review count and positive proportion for the same query.
- Review language(s), purchase type, all/positive/negative review filter, date-range constraints and whether off-topic activity is excluded.
- Query or export provenance and any rounding applied to reported percentages.

Steam's [IUserReviewsService documentation](https://partner.steamgames.com/doc/webAPI/IUserReviewsService?l=english) distinguishes the first-page summary totals from the page's number of returned reviews. Request all review types for summary totals; record the language and purchase filters explicitly. The default language is English, purchase scope is Steam purchases, and off-topic activity is excluded unless changed. Do not add a game's repeated summary count across pages. The [Steamworks review policy](https://partner.steamgames.com/doc/store/reviews) also distinguishes reviews that can be read from those that contribute to the store rating. Review changes, removals and scope changes mean a current collection of surviving reviews is not a historical snapshot.

## Fictional observations

Assume the same App ID, unchanged filters, and exact illustrative percentages. The release date is May 1, 2026.

| Capture (UTC) | Query total | Positive share | Count ≥500 | Count ≥500 and share ≥95% |
| --- | ---: | ---: | --- | --- |
| May 1 00:00 | 480 | 90% | No | No |
| May 3 00:00 | 505 | 94% | Yes | No |
| May 5 00:00 | 512 | 96% | Yes | Yes |
| May 7 00:00 | Unknown (error) | Unknown | Unknown | Unknown |
| May 9 00:00 | 498 | 96% | No | No |

For these observations:

- The **first observed count milestone** is May 3: 48 hours since the example release date. An observed below-to-above transition lies between the May 1 and May 3 captures, but the first-ever crossing time is unknown.
- The **first observed joint milestone** is May 5: 96 hours since release. Its below-to-above transition lies between May 3 and May 5. The two milestones are not interchangeable.
- May 7 is not zero reviews. The series may contain unseen crossing/re-crossing events even within a successful observation interval. The May 9 drop does not erase the earlier recorded milestone.
- If a series begins above threshold, the true crossing is left-censored (already occurred by the first observation); do not assign it to that date or project backward from a growth rate.
- If a filter changes between samples, mark a new series. If an error separates valid captures, report the wider interval or the observed milestone alone, not an exact date inferred from missing data.

The joint threshold is an illustrative analysis rule, not a reconstruction of Steam's rating algorithm. If only a rounded percentage is available at the threshold, use an exact numerator and denominator with compatible scope or report uncertainty. Record the platform's displayed score label separately.

## Applying this to TubeText

The [Steam Reviews Scraper output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) describes `type` (review/game/insights), `status`, `gameId`, `reviewScore`, `totalReviews` (chosen language), `positivePercent`, and review-level `createdAt`, `steamPurchase` and `recommended` fields. Verify successful game rows and actual scope before creating an independent timestamped series; optional/missing fields must remain unknown. Do not treat the row count of a bounded review export as the query's total, confuse a review creation date with the time of observation, or infer private sales, unique buyers or revenue. The schema does not promise point-in-time historical score reconstruction. This is a static example; no Actor was run. See [current pricing](https://apify.com/tubetext/steam-reviews-scraper/pricing) before using any billed service.
