# Separate Steam Early Access reviews from release feedback

An older review can be edited after a game leaves Early Access. That does not make it a newly created release review. [Steamworks GetAppReviews](https://partner.steamgames.com/doc/webapi/IUserReviewsService?l=english) documents separate creation and update timestamps, plus `written_during_early_access` for Early Access. [Valve's review guide](https://partner.steamgames.com/doc/store/reviews) notes that the Early Access label is removed when a player updates their review after the game leaves Early Access. For a repeat export, see [how to compare old and new snapshots](steam-early-access-flag-after-review-edit.md).

### Build the cohort before counting complaints

Fictional game released on June 10 at 17:00 UTC. These rows show how to label review records, not actual Steam data:

| Review | Created (UTC) | Last updated (UTC) | Early Access flag | Cohort |
| --- | --- | --- | --- | --- |
| A | June 7, 09:00 | June 11, 08:20 | false now; true in saved June 9 snapshot | Originally Early Access; edited after release |
| B | June 10, 21:00 | June 10, 21:00 | false | Created after release |
| C | June 9, 15:00 | June 9, 15:00 | not present | Before release; Early Access status unknown |

For a report on newly written release feedback, count B, not A or C. Keep A in a separate post-release edits review if useful. Without a saved earlier revision, the last edit date alone cannot tell you which claim changed. A review's cohort does not establish which game build the player used.

1. Record the app ID and verified release timestamp for that game. If only the day is known, leave ambiguous same-day rows unclassified.
2. Match the sampling window, language, purchase filters, and sort order before comparing cohorts. Keep missing flags unknown rather than converting them to false.
3. Count distinct review IDs and label results as a sample unless the export covers the defined population. If you are comparing bug themes, inspect the actual review text for what happened and on which build, if stated.

The [TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) documents exports of Steam review text and timestamps; check your output for the Early Access flag or use Valve's documented field when that split is required. See [pricing](https://apify.com/tubetext/steam-reviews-scraper/pricing) before collecting data. TubeText Labs maintains the Actor. The table is a static example; no run was made.
