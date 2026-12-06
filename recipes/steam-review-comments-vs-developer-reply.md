# Steam review comments are not developer replies

If you're triaging Steam reviews, a busy comment thread isn't proof that the developer answered. Conversely, don't assume a review without a visible answer was never handled privately.

Valve's [IUserReviewsService](https://partner.steamgames.com/doc/webapi/IUserReviewsService) documents these as separate fields:

| Field | What it tells you |
| --- | --- |
| `comment_count` | Number of comments posted on the review, not their authors or contents |
| `developer_response` | Text of the developer's response, if present |
| `timestamp_dev_responded` | When Steam says the developer responded, if provided |
| `timestamp_updated` | When the review itself was last updated, not the developer reply time |

## A worked triage sample

The following four rows are synthetic and show what was returned at one observation time:

| Review | Returned comment count | Returned developer response | Triage |
| --- | ---: | --- | --- |
| A | 5 | None | Active thread, no developer response observed |
| B | 2 | “Fixed in 1.4.2.” | Response observed; verify the fix separately |
| C | 3 | None | Active thread, no developer response observed |
| D | Not present | Not present | Incomplete export; check the source before assigning status |

Only one of A–C has a visible developer response in this sample. The ten comments across A–C don't count as ten replies or ten resolved issues. D isn't evidence of zero comments. For a response-rate report, keep rows you couldn't verify separate, and print the sampled window beside the result.

For a backlog, prioritize the issue and its severity first. Keep the review ID and observation time so a later export can show a response added to the same review without counting it as a new review. For time-to-response, use the response timestamp when present; don't substitute the time the review was edited or collected.

[TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper/output-schema) documents `developerResponse` in its review output. Use that for visible-response checks. If you need a comment count or the response timestamp, check the actual export for those fields before relying on them; Valve documents them in its own API. This example did not run the Actor or post any replies.
