# Distinguish Steam helpful votes from current review-list placement

A review with many helpful votes need not be on the first page of a game's current review list. A review missing from a capped export is not necessarily deleted.

A [Steam discussion from November 2026](https://steamcommunity.com/app/1151340/discussions/0/570429562442406283/) describes a review reportedly visible from its author profile but missing from the game review browsing results despite hundreds of helpful votes. Other participants report differences when filtering by creation date. Those are user observations, not verified moderation or deletion events.

## What each field can tell you

Valve's [IUserReviewsService documentation](https://partner.steamgames.com/doc/webapi/IUserReviewsService#GetAppReviews) distinguishes raw helpful votes from weighted helpfulness. Its Helpful filter ranks by review quality by default; turning off quality ranking instead uses a weighted score, with further restrictions in some time windows. In Helpful mode, the actual searched window can widen if no reviews fall within the requested window (`day_range_used`). Neither raw votes nor an arbitrary local sort is a substitute for an observed result position.

The [TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) documents `votesHelpful`, `votesFunny`, `createdAt`, `text` and `language` in its [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema). Its [input schema](https://apify.com/tubetext/steam-reviews-scraper/input-schema) supports `sort: helpful` or `recent` (date filters use Recent), review language and a per-game cap. The schema does not document provider quality scores, actual Helpful window, native review ID or a platform-wide rank. Treat export order as sample order, not the rank on a store page. Do not assume order survives transformations or joins.

## Static audit

Five invented review IDs are placeholders, not documented TubeText output. Assume a separate, authorized check of exact native review identity, along with the list observed at one time for a single game and one scope.

| Review | Direct observation | Helpful votes if known | In observed list | Evidence |
| --- | --- | ---: | --- | --- |
| A | accessible | 7 | yes, position 1 | observed in sample |
| B | accessible | 50 | yes, position 2 | observed in sample |
| C | accessible | 400 | no | exists, not observed in sample |
| D | not checked | 230 (older export) | no | direct status unknown |
| E | check failed | unknown | no | source check failed |

Sorting A and B by the raw number of votes would place B first, whereas the actual observed order places A first. C may be outside the capped result, ranked lower, filtered by scope, or affected by other list behavior. We have no evidence of the reason. D's older vote value is historical, and E's failed request is not proof of deletion.

Store your own observation metadata separately from the raw review rows:

- requested game ID, language, review type, purchase filter, date filters, requested sort, and limit;
- time of retrieval, actual returned count, and whether truncation/completeness is known;
- native review identity only if verified independently;
- direct-observation status and timestamp, and list position only within the actual sample.

If a native identifier is unavailable or an identity match is ambiguous, leave it unresolved rather than guessing from the reviewer's name or the text. Do not scrape private profiles or circumvent access restrictions.

For trend reporting, compare like-for-like query scopes. If the window, cap, filter or retrieval status changed, mark the comparison rather than attributing disappearance to deletion. Record an observed direct result and independently verified removal separately. A successful export cannot certify complete coverage; an empty or failed export cannot certify zero reviews.

This is a static downstream audit, not a reproduction of the forum report or a test of Steam's current ranking algorithm. No Actor was run. For any additional authorized collection, see [current pricing](https://apify.com/tubetext/steam-reviews-scraper/pricing).
