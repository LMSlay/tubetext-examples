# Steam wishlist purchases by purchase date are not additions by cohort

A release-week review spike can help a studio choose complaints to investigate. It cannot tell the studio the number of wishlists that converted, or which month those buyers originally wishlisted the game.

## Collect two separate evidence sets

1. For your own game, export the authorized wishlist report from Steamworks Sales & Activation Reports. Record the App ID, report export time, date range and timezone. Steam describes wishlist activity as additions, purchases and deletions; its download distinguishes `DateLocal` (Pacific date of the wishlist purchase) and `MonthCohort` (month of addition). The newest day is not included in the daily update. Do not silently turn unavailable dates into zero.
2. Use [TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) for a separate public evidence set: App IDs, review text, date, recommendation, playtime, language and votes, with documented filters. Preserve each run's collection time, filter settings, returned count and review identities. The optional report summarizes a bounded review sample, not every purchaser. See the [input](https://apify.com/tubetext/steam-reviews-scraper/input-schema) and [output](https://apify.com/tubetext/steam-reviews-scraper/output-schema) before choosing the scope. There is no documented private Steamworks wishlist export in this Actor.

Keep the exact same App ID and reporting boundaries when placing the two sources side by side, but never join a public review author to a private buyer or assume a public review is a wishlist conversion.

## Static example (invented counts)

Suppose an authorized normalized export gives the following *wishlist purchase* counts. The illustrative week is seven Pacific dates, and both week-end reports are complete.

| Wishlist addition month | Purchases Nov 9–15 | Purchases Nov 16–22 | Observed purchases in both weeks |
|---|---:|---:|---:|
| September | 36 | 24 | 60 |
| October | 60 | 40 | 100 |
| November | 24 | 36 | 60 |
| Total | 120 | 100 | 220 |

Only 24 of the first week's 120 purchases belonged to the November cohort. Monday release activity is therefore not equivalent to new wishlists. This table shows purchase composition (20% of the first week's purchases were from the November cohort); it does **not** yield a 20% wishlist conversion rate.

The same source might report 300 November additions and 50 deletions during the first week. Those are changes in a different measure, not a denominator for the 120 purchases across all three cohorts. Even dividing 24 by 300 does not establish an eventual November conversion rate: the addition period is incomplete, the cohort can mature at different times, and report eligibility and counting semantics must match first.

Separately suppose public review exports contain 44 and 68 rows with 30 and 39 positive recommendations, respectively. If each is a reliable, deduplicated sample, the observed positive shares are 68.2% and 57.4%. Those review denominators are 44 and 68, **not** 120 and 100. They do not represent the number of all players, sales or wishlisters.

## Decision checklist

- Export purchases grouped by purchase date for release-week operational activity; group by addition cohort for maturation. Retain both dimensions, rather than assigning every purchase to its purchase month as an addition.
- Report cohort conversion only when the authorized denominator, measurement start, fixed follow-up interval and counting eligibility are verified. Compare equally mature cohorts, not an older completed cohort against today's partial cohort.
- Review samples may include customers who obtained the game differently, may be edited later, and need not follow the purchase date. Keep source and scope visible; no inference of sales, private wishlist totals, purchase identity or causation from a public review spike.
- Record missing report days as unknown and exclude them from complete-period comparison. This is important when the source excludes the latest date.
- For competitors, public game/review data can support feature and complaint analysis. Leave their wishlist conversions unknown absent an authorized report or published statement. Do not substitute a universal sales-from-wishlists multiplier.

## Sources

- [Steamworks wishlist reporting: date and cohort definitions, daily completeness](https://partner.steamgames.com/doc/marketing/wishlist/reporting)
- [Steamworks wishlists: notification and visibility limitations](https://partner.steamgames.com/doc/marketing/wishlist?l=english)
- [TubeText Steam Reviews Scraper public documentation](https://apify.com/tubetext/steam-reviews-scraper)

The table and calculations are static examples, not observed game results, a live Actor run, a Steamworks integration, or a revenue forecast.
