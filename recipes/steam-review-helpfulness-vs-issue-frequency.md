# Separate Steam helpfulness votes from the number of issue reports

A Steam review with 40 helpful votes may be a useful reproduction lead, but it is still one written report. Steamworks’ [GetAppReviews reference](https://partner.steamgames.com/doc/webapi/IUserReviewsService#GetAppReviews) distinguishes three fields that are easy to confuse:

- `voted_up`: whether the author recommends the game.
- `votes_up`: how many users voted this review helpful.
- `weighted_vote_score`: Steam’s helpfulness score, not a complaint count or a recommendation share.

## Decide what to read and what to count

A fictional sample has four unique reviews from one game. The example manually checks whether each actually reports a startup crash.

| Review | Recommends? | Helpful votes | Helpfulness score | Confirmed startup crash in the text? |
|---|---|---:|---:|---|
| A | No | 40 | 0.65 | Yes |
| B | Yes | 9 | 0.85 | No |
| C | No | 1 | 0.55 | Yes |
| D | Yes | 0 | 0.50 | No |

A has the most helpful votes and B the highest helpfulness score. Neither makes the crash count 40 or 41. In this sample, **two of four reviews report a startup crash**. Their 41 helpful votes are reactions to the two texts, not 41 additional cases. The two positive recommendations are likewise separate from both helpfulness measures.

Use high-engagement reviews for investigation, then count labels across a clearly defined set of unique reviews. Save the app, dates, language, selection mode and sample size. Even a complete review sample is not a count of affected game installs or players. A Helpful-ranked sample should not be extrapolated to the broader player base. If you combine that sample with Recent, [deduplicate the review IDs first](steam-review-dedup-helpful-recent.md).

The [TubeText Steam Reviews export](https://apify.com/tubetext/steam-reviews-scraper) can supply documented public review text for evidence checks. Confirm whether your actual export includes each separate helpfulness field before relying on it; leave unavailable fields unknown. This example uses fictional rows, not a Steam sample or an Actor run.
