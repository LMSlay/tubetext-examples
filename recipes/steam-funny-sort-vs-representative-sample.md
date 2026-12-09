# Steam's funniest reviews are a reading list, not a representative feedback sample

Steamworks documents a Funny sort on [GetAppReviews](https://partner.steamgames.com/doc/webAPI/IUserReviewsService#EUserReviewsAppReviewsFilter), ranked by funny votes. It is a way to find examples. A funny vote is different from the reviewer's recommendation, a helpfulness vote, or an independent report of a bug.

| Fictional review ID | Recommended | Funny votes | Mentions a crash |
| --- | --- | ---: | --- |
| 101 | Yes | 85 | No |
| 102 | No | 26 | Yes |
| 103 | Yes | 0 | Yes |
| 104 | No | 0 | No |

If only the first two rows came back, one of two reviews mentions a crash. Reporting 26 mentions would count votes as reviews. Reporting that 50% of players had a crash would mistake a selected review sample for the player base.

For release feedback, define the game, review creation window, language and purchase scope. Keep the sampling sort and cap with the export. Mark the funny-ranked set as illustrative; count unique review IDs in a separate fixed-window sample for a review-text rate and show its denominator. Do not pool two rankings without removing overlaps. Even complete review coverage is not crash telemetry.

[TubeText's Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) documents separate recommendation, text and funny-vote fields. You can preserve those fields as separate columns; this guide does not claim the scraper exposes Valve's Funny sort. This is a fictional example, not a Steam or Actor run.
