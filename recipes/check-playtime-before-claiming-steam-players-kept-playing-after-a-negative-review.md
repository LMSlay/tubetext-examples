# Did a Steam reviewer keep playing after the negative review?

A negative review that shows 2.5 hours at review time and 6 hours total does not, on its own, show that the player spent another 3.5 hours in the game **after giving it a negative recommendation**. The recommendation you see now may not be the one they originally posted. That distinction matters when writing a player-research report or deciding whether an onboarding issue persisted.

[Steamworks](https://partner.steamgames.com/doc/webapi/IUserReviewsService) documents the current recommendation, review creation and update timestamps, and separate at-review and lifetime playtime fields. The two playtime values are durations in minutes at the source. An update timestamp is not a record of what the text or recommendation said before the update. Do not assume how the at-review duration is recomputed on edit if your source does not document that behavior.

| Fictional evidence | What to write in the report |
| --- | --- |
| One capture: negative, 2.5 hours at review and 6 hours total | Negative in the capture; the two reported durations differ. The sequence of recommendation and play is not established. |
| First capture: same review ID, negative, 2.5 total hours. A later capture: 6 total hours | Steam's reported lifetime total rose by 3.5 hours between captures after the earlier negative recommendation was observed. This does not show that the rating stayed negative throughout, or that the game had active input during all recorded time. |
| Earlier capture positive, later capture negative with 6 total hours | The observed recommendation flipped. The snapshots alone cannot place the added time before or after the flip. |
| Only lifetime playtime survives an exporter change | Keep at-review playtime unknown. Do not retroactively fill it with lifetime hours or use it in an onboarding threshold. |

## Keep the evidence with the claim

Keep the app ID and source's native review ID where available, UTC capture time, recommendation, both raw durations, units and source. Preserve the original timestamps separately from the capture timestamp. Don't join two rows just by matching the display name or text. Don't infer an entire game's retention from reviewers who happen to appear in your sample.

[TubeText's published Steam review schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) lists separate, nullable `playtimeAtReviewHours` and `playtimeTotalHours` fields in hours. Verify coverage on your actual export and don't assume the documented columns form a historical review log. Use only existing authorized captures to check a historical claim. See the [playtime and sample boundaries note](steam-review-playtime-and-sample-boundaries.md) for the difference between native minutes and filter hours. This is a documentation example; no live collection or Actor run was used.
