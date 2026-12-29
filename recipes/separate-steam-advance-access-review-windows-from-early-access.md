# Separate Steam Advance Access reviews from Early Access and launch reviews

Some games have public reviews before the standard edition becomes playable. That does not mean Steam has received reviews from people who could not play the game, nor does every pre-launch timestamp identify an Early Access review.

## Three distinct release concepts

- **Steam Early Access** is a development arrangement for a playable unfinished game. Steam's [Early Access documentation](https://partner.steamgames.com/doc/store/earlyaccess?l=english) explains its purpose.
- **Advance Access** is an earlier play opportunity attached to an eligible pre-purchased package before the general full release. Steam's [Advance Access documentation](https://partner.steamgames.com/doc/store/advancedaccess?language=english) says players may already submit reviews and concurrent-user counts can be shown during this period.
- **Pre-release review** is a label Steam can apply to feedback written after receiving a copy before release, often through a release-override key. Steam's [review documentation](https://partner.steamgames.com/doc/store/reviews) distinguishes that label, Advance Access display, and Early Access marking. It also distinguishes which reviews contribute to the review score based on Steam purchase eligibility.

A date window and access entitlement are not the same data. A review timestamp during Advance Access is a temporal observation, not evidence by itself of buying the deluxe edition. Keep explicit labels, purchase flags and the title's verified release schedule separate.

## Static launch comparison

Suppose an invented full-release title has an officially announced Advance Access interval from February 10, 2027 at 18:00 UTC through February 13 at 18:00 UTC (the latter is the start of the full release). Assume every valid row is counted once by its creation timestamp, and all comparison boundaries below are UTC.

| Review creation-time window | Returned unique reviews | Positive recommendations | Observed positive share |
|---|---:|---:|---:|
| Before Advance Access (example pre-launch period) | 5 | 4 | 80% |
| Advance Access interval | 24 | 18 | 75% |
| First 72 hours of general release | 60 | 39 | 65% |

These are **date-bucketed samples** only; creation dates do not establish when each row first became visible. If explicit source evidence identifies four of the 24 middle-window reviews as pre-release copies, record those four separately for an access-type analysis. The remaining 20 are unclassified by specific edition unless further evidence exists. Do not label them all deluxe buyers. The 10 percentage-point difference in observed positive shares is not proof of a change in overall player satisfaction, the effect of Advance Access, or Steam's aggregate review score; sample composition differs.

Boundary examples: a review created at Feb 13 17:59:59 UTC belongs to the Advance Access interval, while one created at 18:00 UTC falls into the general-release interval. A review created during the former and edited after 18:00 remains one original creation event, with a separately recorded later edit. It does not become a new launch review.

## Build a reproducible report

1. Record the title's App ID, source URLs, announced access and full-release timestamps, source time zone and export time. Do not assume a store release date without a reliable hour resolves an intraday boundary.
2. Keep the documented review identity, original creation time, updated time when available, purchase/free-copy/early-access flags and recommendation. Record missing fields as unknown. A general Early Access flag does not identify a paid Advance Access package.
3. Compare same-length, clearly bounded windows if the question is about post-access versus launch experience. More reviews or different language, purchase, sorting or filtering conditions change the comparison. Do not treat the title's current aggregate score as the score of the earlier cohort.
4. For an existing authorized [TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) export, use documented recommendation, time, playtime, language, purchase and access-related fields where available. The [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) does not establish a reviewer's specific pre-purchase package. Collect only necessary public evidence; do not identify or contact individual reviewers. If the source does not supply an access label, leave entitlement unknown.
5. Use the resulting theme comparison to investigate reproducible issues and distinguish original reports from edits. Treat private purchases, refunds, revenue, package conversion and actual build history as separate authorized sources, not quantities inferred from reviews.

All figures, dates and game details are fictional. This is a static analysis exercise, not an observed game, a Steamworks integration, a live Actor run, or a Steam review-score reproduction.
