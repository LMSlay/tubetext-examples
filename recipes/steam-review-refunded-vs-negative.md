# A refunded Steam review is not the game's refund rate

A review can be marked as refunded and still recommend the game. Another review can be negative without a refund. If you're looking for possible reasons people leave, group those signals separately. If you need the percentage of customers who refunded, don't calculate it from reviews.

## A fictional export

| Review | Recommended? | Refund flag |
| --- | --- | --- |
| A | Yes | Yes |
| B | No | No |
| C | No | Unknown |

A is a recommendation by a reviewer whose record indicates a refund. B is negative feedback without a refund flag set. C could be included in sentiment counts, but its refund state is unknown. None tells you the number of copies sold or the total number of refunded purchases.

[Valve's GetAppReviews documentation](https://partner.steamgames.com/doc/webapi/IUserReviewsService) lists `refunded` on native review rows, separately from the recommendation and purchase fields. Check that your actual export includes the flag before using it; don't turn an absent column into false or infer it from negative sentiment. [TubeText's Steam reviews](https://apify.com/tubetext/steam-reviews-scraper) can be used to review public feedback. Verify its output schema or your saved rows before depending on any native-only field.

For your own game, Valve documents refund stats and buyer notes in [Steam's partner refund report](https://partner.steamgames.com/doc/finance/refunds). That's a separate source from public reviews. Check the report's period and population before comparing versions or markets. Do not infer a competitor's refund rate from a capped review sample.

These are synthetic rows. No live export, partner report or Actor run was used.
