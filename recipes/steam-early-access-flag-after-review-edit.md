# Why a Steam Early Access review can lose its flag after launch

A launch report can count an old review twice, or quietly move it into the wrong cohort. Valve says that when a player updates an Early Access review after the game releases, the Early Access flag is removed. The updated review isn't a newly created launch review.

## Compare snapshots by review ID, not by flag

Save the app ID, review ID, observation time, creation and update times, the raw Early Access value, and the recommendation. Preserve a missing flag separately from an explicit false. Valve's [GetAppReviews fields](https://partner.steamgames.com/doc/webapi/IUserReviewsService?l=english) distinguish the two timestamps and identify reviews by `recommendationid`. Keep the query's language, purchase, sorting and sampling choices with each snapshot.

A fictional game reaches 1.0 on June 10 at 17:00 UTC:

| Review | Created | Snapshot on June 9 | Snapshot on June 12 | June 10–12 report |
| --- | --- | --- | --- | --- |
| 101 | June 8 | Flag true, negative | No Early Access label, positive; updated June 11 | Same review; one observed recommendation change, zero newly created reviews |
| 102 | June 11 | Not observed yet | Flag false, positive; created June 11 | One newly created review in the release window |
| 103 | June 8 | Not in this snapshot | Flag false; updated June 11 | Pre-release creation; original Early Access label and original sentiment cannot be recovered from this snapshot |

In the observed records there is **one new positive review**, not two. Review 101 is a separate switch among older reviews. For 103, an earlier missing snapshot is not proof that the review didn't exist. You can infer a pre-release creation from the verified UTC date, but not the original label or wording. A release-window sample is not the game's store-wide score. The flag also does not tell you which game build somebody played.

Use this check when comparing repeat exports. For a single after-launch snapshot use the [release cohort checklist](steam-review-early-access-vs-current-release.md). [TubeText's Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) describes public review exports; inspect your own saved export for stable review IDs and observed flags before assuming it supports a row-by-row comparison. If those fields aren't present, the relevant fallback is Valve's documented public fields, not guessing from names or similar review text.

Source: [Steamworks User Reviews: Early Access review labels](https://partner.steamgames.com/doc/store/reviews). Static worked example only; no live game or Actor run.
