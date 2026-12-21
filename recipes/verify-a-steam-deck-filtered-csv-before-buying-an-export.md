# Verify a Steam Deck–filtered CSV before buying a review export

If you need a Deck-only support queue, ask for a small sample with **the game App ID, the exact filters, and the review recommendation IDs** before committing to a bulk export. A dashboard can have a Deck toggle without applying it to the CSV.

1. Pick one game with both Deck-majority and other reviews. Match language, sort, purchase type, and time window. Sample the same captured window; do not compare different moving pages by count alone.
2. Ask for a filtered preview and its CSV. Compare recommendation IDs where both are available. If the preview and file intentionally cover different page limits, compare the shared range and record the limit. If IDs aren't visible, don't call this an exact match.
3. If the file includes both official playtime fields from the time of the review, verify they use the same unit. Under [Valve's definition](https://partner.steamgames.com/doc/webapi/IUserReviewsService?language=english), Deck playtime must be **more than half** the total. Missing playtime is unknown, not zero; impossible values such as Deck minutes greater than total need inspection.
4. Reject a device-filter claim that relies only on the words “Steam Deck” in the review. Record missing IDs, unexpected rows, and the number of usable distinct reviews before comparing export prices.

**Fictional example:** The preview is A and B; the matching CSV is A, B and C. When C has 100 Deck minutes out of 200 total, it fails the strict-majority check. Ask whether the filter was applied to export before paying for more rows.

The [TubeText Steam Reviews output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) documents total playtime at review; it does not establish a Deck-specific filter or Deck minutes. Treat the public export as a general review dataset unless you explicitly verify those capabilities. This is an acceptance checklist, not a tested integration or a compatibility verdict.
