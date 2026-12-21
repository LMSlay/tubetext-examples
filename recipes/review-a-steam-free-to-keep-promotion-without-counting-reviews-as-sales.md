# Review a Steam Free to Keep promotion without counting reviews as sales

Steam's [Free to Keep](https://partner.steamgames.com/doc/marketing/discounts/freetokeep) is a limited window to claim a permanent license. It isn't a Free Weekend. Valve says reviews from those licenses do not count toward the game's store review score. A public review can still be valuable feedback.

## Keep separate records for claims, play and reviews

1. Record the exact base-game App ID, offer window in UTC and relevant updates. Use the actual promotion dates, not the dates of public announcements.
2. From authorized publisher records, capture offer claims and paid units separately. Record unique launches by the claim cohort only if a reporting source actually links that cohort to launches. Otherwise leave the cohort count unknown; all-game launches don't fill the gap.
3. For feedback, take comparable public review samples before and during the window. Match languages, recommendation filters and sort. Record cap, date boundaries, review creation time where available, and when you collected the sample. Separate recurring reports worth reproducing from claims about how prevalent the problem is. A review written during the window doesn't tell you when or how that person acquired the game.
4. Report the store score separately. [Steamworks' review documentation](https://partner.steamgames.com/doc/store/reviews) describes other routes to writing reviews without a Steam purchase. Neither a non-purchase classification nor a first-time review isolates this promotion.

### Fictional example

A studio sees 8,000 campaign claims, 420 all-game launches and 36 new public reviews. It cannot call 420 ÷ 8,000 an activation rate unless those launches are confirmed unique claimants. Nine reviews describe the same controller problem: check the reported configurations and try to reproduce it. The nine reviews aren't nine confirmed claimants, nine refunds or a measure of prevalence among all players. If paid units aren't available, say so rather than imputing them from reviews.

### Optional public review sample

The [TubeText Steam Reviews Scraper input schema](https://apify.com/tubetext/steam-reviews-scraper/input-schema) documents App ID, date, language, review type and purchase filters. Keep the purchase-only filter off for the broad feedback sample, and check the resulting rows against your scope. This is a static workflow, not an Actor run or a claim that it isolates promotion licenses, returns complete history, or accesses private publisher reports.
