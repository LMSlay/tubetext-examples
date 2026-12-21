# Separate Early Access reviews from new Steam 1.0 feedback

If an old review was edited after launch, treat it as an update, not a new review. Counting it as a new review can send the team chasing a complaint about a feature that wasn't yet available.

For example, [Supergiant's 1.0 announcement](https://www.supergiantgames.com/blog/hades2-now-available/) dates the Hades II release to September 25, 2025, and says that update added the story's true ending. An Early Access review and a newly written 1.0-era review may be talking about different things even if both mention the ending.

## Check before you brief the release team

1. Record the Steam app, official release cutoff and timezone, review ID, original publication time, most recent update time, and your observation time. If you know only the release day, leave same-day boundary cases unresolved until you have a release time.
2. Make three groups: **pre-launch with no observed post-launch edit**, **pre-launch edited after launch**, and **first written after launch**. Leave unknown timestamps in a separate bucket. [Steamworks says](https://partner.steamgames.com/doc/store/reviews) a post-release edit can remove the Early Access badge on the store page. Don't use an absent badge to infer the review started after launch.
3. For new reviews and updates use separate collection passes. [Steamworks](https://partner.steamgames.com/doc/webapi/IUserReviewsService) documents that both ends of its date range constrain when a review was *created*, even when you select the Updated sort. Don't use a launch-to-today creation filter on the pass looking for edits to older reviews. Keep stable IDs and a dated prior snapshot if you're measuring wording or recommendation changes.
4. Label the build actually discussed only when you have evidence for it. A post-launch edit might fix a typo or describe an older build. The timestamp alone doesn't prove that the reviewer tried the new feature, or that their recommendation flipped.

**Illustrative only:** A review first published on September 20 and edited on September 28 belongs in the **pre-launch edited after launch** group. One snapshot on September 29 can show its current text and recommendation, not what it said on September 20. A review first published on September 28 belongs in the **first written after launch** group, even if the author says they last played before launch.

TubeText maintains this guide. The [Steam Reviews Scraper output documentation](https://apify.com/tubetext/steam-reviews-scraper/output-schema) lists a nullable review date. It does not document the native review ID, last-edit timestamp, or Early Access flag, so don't assume its export alone can reproduce the three groups. Use the documented Steam source or verify that your export actually preserves those fields before relying on a paid workflow. This guide is not a live Actor run or a measurement of Hades II reviews.
