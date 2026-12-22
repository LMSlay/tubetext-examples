# Preserve the last verified Steam review summary when a refresh is missing

A game dashboard can ingest a fresh complaint sample without receiving a fresh overall review score. Update the sample and the relevant summary independently, rather than clearing the last valid score.

## 1. Give summary observations their own scope

[Valve's GetAppReviews documentation](https://partner.steamgames.com/doc/webapi/IUserReviewsService) distinguishes:
- `num_reviews`: rows on one response page;
- `total_matching`: reviews matching the request;
- the review-score and aggregate count fields, present on the initial page only when both vote types are requested.

The [TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) advertises separate review, game-summary and optional AI-insights records. Extract the game-summary records independently of the negative-only complaint sample. Record the app ID, language and applicable scope, collection time and run status. Do not assume a filtered export establishes the entire store's rating. Consult the actual summary fields from your completed exports.

## 2. Handle a missing refresh explicitly

Maintain both the last successful observation time and the last attempted refresh time. A missing summary, failed request, incompatible scope or partial record is not a new observation. Leave the previous successful value intact and indicate why it has not been refreshed. Do not advance its successful observation timestamp to the failed attempt.

The [PublisherIQ collector's public migration notes](https://github.com/draknorr/piq/blob/main/docs/api/steam-api.md) describe rejecting invalid summary counts while retaining prior successful metrics. Its documented local tests and probes are not proof of an operational TubeText integration.

## 3. Check a small dashboard fixture

All values below are fictional.

| Event | Current observation | Display decision |
|---|---|---|
| 09:00 verified matching-scope summary | 800 positive, 200 negative | 1,000 total; 80% positive as of 09:00 |
| 10:00 negative-only sample | 20 complaint rows; no fresh summary | Keep 09:00 summary marked not refreshed |
| 11:00 unsuccessful refresh | No verified counts | Retain 09:00 time, record failure |
| 12:00 summary with conflicting total | 800 positive + 200 negative but total 400 | Reject inconsistent refresh |
| 13:00 valid same-scope summary | 804 positive, 201 negative | 1,005 total; 80% positive as of 13:00 |
| Different positively identified app | Valid summary with all counts zero | Report zero reviews, not 0% positive |

An explicitly verified zero count differs from a missing field. With zero total reviews there is no positive-fraction denominator. Do not infer global review removal just because a capped page is empty.

This is a downstream data-quality recipe, not an assertion of how the Actor implements Valve's API, a report of an Actor bug, or a guarantee of completeness. No new Actor runs were performed.
