# Read Steam review access flags without counting customers

Use this before reporting feedback from Steam buyers alongside feedback from people who accessed the game through other routes. A review row is not an order, and a missing disclosure is not proof of a payment.

1. **Keep two columns, not one.** Record the publisher's Steam-purchase flag and the reviewer's received-for-free checkbox separately. Use three states for each (true, false, unavailable). An externally purchased key is not a Steam purchase; it can still be a paid transaction somewhere else.
2. **Don't derive refund status.** A purchase flag describes the purchase route. The official API separately documents a refund flag. If your export does not provide it, don't count a Steam-purchase review as an unrefunded sale.
3. **Hold the sample constant across comparisons.** Record language, dates, sort, returned row count and the purchase filter. In Valve's API, all purchase types does not automatically include reviews from off-topic activity periods. An individual off-topic moderation mark and a review-bomb period have different effects; follow the source's stated handling rather than excluding suspicious-looking rows ad hoc.
4. **Report three numbers with different labels.** Report the visible headline and its count as a platform observation, the number of rows in your defined review sample, and the number of those rows with the relevant access flags. Don't label any as total players, unique customers or refund-adjusted sales.

| Synthetic flags or observation | Safe label |
| --- | --- |
| Steam purchase false, received for free false | No Steam purchase indicated; payment elsewhere and free access are unverified |
| Steam purchase false, received for free true | Reviewer disclosed free access; exact distribution route unknown |
| Steam purchase true, refund field missing | Steam purchase indicated; refund status unknown |
| Seven useful reports in eleven sampled rows, store headline counts seven reviews | Two independent counts; matching numbers do not prove matching membership |

Valve's [user-review policy](https://partner.steamgames.com/doc/store/reviews) explains who may review and whose reviews contribute to the score. The [current review API reference](https://partner.steamgames.com/doc/webapi/IUserReviewsService) documents the purchase filter, flags and treatment of off-topic activity. See also the [general Steam score scope checklist](steam-review-score-scope-checklist.md).

[TubeText Steam Reviews](https://apify.com/tubetext/steam-reviews-scraper/input-schema) documents a Steam-purchase option and [separate flag fields](https://apify.com/tubetext/steam-reviews-scraper/output-schema). This static example doesn't verify upstream coverage, refund export, control of off-topic filtering, or reproduction of the headline. No live run or third-party review collection was used.
