# Why Steam review scores can change without a new review after a Free Weekend

A game's Free Weekend gives temporary access to the **same base-game App ID**, not a separate Playtest or demo. Valve's [Free Weekends documentation](https://partner.steamgames.com/doc/marketing/discounts/freeweekends) says reviews from people using that offer are readable but excluded from the score until they buy the game. This is a reason to measure review creation separately from changes in the population eligible for the score.

For example, [Descenders Next's December 2026 announcements](https://steamcommunity.com/app/2375530/) combine a Free Weekend with a discount and a skiing update, followed by two hotfixes. An observation made after the promotion is therefore neither a clean test of the Free Weekend alone nor evidence that a particular reviewer played a given build.

## Observe the same review population twice

Use authorized public review data and stable source IDs. Preserve the App ID and exact review ID as strings (the official [IUserReviewsService](https://partner.steamgames.com/doc/webapi/IUserReviewsService) documents an unsigned 64-bit recommendation identifier), creation and update timestamps, positive/negative vote, Steam purchase classification, free-acquisition declaration, refund flag when available, filters, observation time and coverage.

- Compare the same App ID, language, review-creation window, and off-topic policy with compatible pagination. Capture both purchase categories; the official API defaults to Steam purchases.
- A review present in both snapshots with a changed purchase classification is a **cohort transition**, not a newly posted review. The time of observation does not establish the transaction timestamp, promotion membership, or the time the store score was recalculated.
- Keep newly seen reviews, changed votes or text, classification transitions, missing rows and missing fields separate. A row missing from a bounded or unsuccessful query is not proof of deletion.
- The free-acquisition declaration is author supplied; non-Steam purchases can have different origins. Do not classify every non-Steam purchase as a Free Weekend participant.
- The anonymous API may return cached data. A single later historical query cannot prove the original purchase classification of older reviews.

## Fictional two-snapshot example

All five reviews were already created at the first snapshot. Assume the same scope, complete rows for this small example, and no eligibility rule other than the purchase classification. The second observation finds one change.

| Review ID | Recommendation | Purchase at A | Purchase at B |
| --- | --- | --- | --- |
| A | Positive | Steam | Steam |
| B | Positive | Steam | Steam |
| C | Negative | Steam | Steam |
| D | Negative | Non-Steam | Steam |
| E | Positive | Non-Steam | Non-Steam |

All-review count stays at 5; the all-review positive fraction stays 3/5 = 60%. In this deliberately simplified eligible population, A has 2 positives out of 3 (66.7%), and B has 2 out of 4 (50%). The difference is about -16.7 percentage points despite **zero new reviews and zero changed votes**. A real store score may also use other eligibility and filtering rules, and we have not observed this fictional transition on a live review.

Do not call the 1 changed classification a paid conversion rate. You do not know how many people tried the game without writing a review, when exactly the purchase occurred, or whether the reviewer participated in the promotion. Valve provides a Free Weekend dashboard with participation and conversion metrics to authorized publishers; use that report for promotion performance rather than inferring revenue from review counts. A discount can continue after the event. [Free to Keep](https://partner.steamgames.com/doc/marketing/discounts/freetokeep) is a separate permanent-license promotion; don't assume the same later-purchase behavior.

## Where TubeText fits

[TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper/output-schema) documents recommendation, creation time, separate review-time and lifetime hours, Steam purchase flag and free-acquisition flag. It is useful for scoped review themes and current sample comparisons. Its published schema does not promise the native review ID, review update time, transaction history, or promo participation. Do not produce exact cross-snapshot transition counts from text matching or a synthetic key. Use an authorized source that supplies stable native IDs if exact matching is required.

This is a static reporting recipe, not a live Actor test, revenue forecast, verified historical conversion cohort, or an attempt to influence reviews. See [current Actor pricing](https://apify.com/tubetext/steam-reviews-scraper/pricing) before requesting data.
