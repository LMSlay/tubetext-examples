# Separate Steam developer replies from player review changes

After a patch, “the team replied” and “the player changed their mind” describe different events. Give them separate counts in your release report.

| Fictional observation | Count as | Do not count as |
| --- | --- | --- |
| The team replies to an old negative review; the player's text and vote match the previous snapshot. | Developer reply | New review or observed vote change |
| The player edits the text but still doesn't recommend the game. | Player text revision | Vote flip |
| The same old review is negative in the baseline and positive in the next snapshot. | One observed negative-to-positive flip | New positive review or proof the patch caused it |
| A newly seen positive review was first posted before the window, and there is no baseline for it. | Older review newly observed | New in this window or verified flip |

## Before you count

- Choose a release window in UTC and keep language, purchase and other filters consistent. Pair observations by app and stable `recommendationid`. Store that ID as text; it is a 64-bit identifier, not a number to do arithmetic on.
- Valve documents separate creation, last-update and developer-response timestamps in [IUserReviewsService](https://partner.steamgames.com/doc/webAPI/IUserReviewsService?l=english). Use the reply timestamp for the visible developer response, and compare the player's current text and recommendation with the earlier snapshot for player-side changes. A timestamp alone cannot tell you whether the vote changed, and two snapshots can miss edits between them.
- Report three denominators: new reviews eligible under the agreed filters, older reviews successfully paired, and replies actually observed. A missing row could reflect a filter, coverage gap or visibility change; don't turn it into a deletion or a vote flip.

[TubeText Steam Reviews](https://apify.com/tubetext/steam-reviews-scraper/output-schema) documents current recommendation, text, creation date and developer-response text. Its [input schema](https://apify.com/tubetext/steam-reviews-scraper/input-schema) describes `onlyNew` for newly posted reviews. The public schema does not promise the stable review ID, last-update time or response timestamp required for the paired audit above. Use it for new-review and theme sampling, not as proof of a complete edit or reply history.

This example is illustrative. No Actor was run and these are not actual review counts.
