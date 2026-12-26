# Compare Steam review recommendations across languages without changing the game mix

When comparing review languages across several games, a pooled positive share can reverse the pattern within individual games simply because the two language samples contain different mixes of games. A localizer or publishing analyst should inspect the within-game results before attributing the pooled difference to language.

A public [discussion of Steam review languages](https://www.reddit.com/r/dataisbeautiful/comments/1yr6aup/more_than_half_of_steam_reviews_in_2026_werent_in/) raised the question of differences in average ratings by language. The example below is independently constructed fictional data, not that study's dataset, a measured Steam result, or proof that any language group behaves differently.

## 1. Set the comparison scope

- Choose exact Steam app IDs, the same review creation date window, and the same purchase/review-type filters. Count both recommended and not recommended rows if computing a positive share.
- Use the platform's recorded review language consistently, or a separately labeled language detection method. Do not identify reviewer nationality, location, supported game language, purchase intent or player population from review language.
- Record source, capture time, sorting, limit, returned count and any missing game-language cells. Recent, helpful and capped exports can cover different portions of the population. Retain only comparable review rows; do not count an aggregate game row or AI summary as another review. Use a documented stable review ID to deduplicate if available; if the export lacks one, avoid merging overlapping runs or claiming unique population coverage.
- If a denominator is absent, or a requested game-language sample failed or was truncated, label that limitation. A zero-row sample is not a zero-percent positive rating.

The [Steamworks review data documentation](https://partner.steamgames.com/doc/webAPI/IUserReviewsService?l=english) distinguishes review creation time, language, recommendation, purchase filters, sorting and query totals from returned pages.

## 2. Report both the pooled and matched-game results

Fictional eligible observations:

| Game | Language X positive / returned | Language X positive share | Language Y positive / returned | Language Y positive share |
|---|---:|---:|---:|---:|
| A | 9 / 10 | 90% | 80 / 100 | 80% |
| B | 60 / 100 | 60% | 5 / 10 | 50% |
| Pooled | 69 / 110 | 62.73% | 85 / 110 | 77.27% |

The pooled comparison favors Y by 14.55 percentage points (computed from unrounded shares). The within-game comparisons favor X by 10 points in both games. Neither calculation is a mistake: the two pools contain different game proportions.

For a descriptive comparison on the same game mix, choose the weights before looking at the result. For example, assign each game 50%:

- X: `0.5 * 90% + 0.5 * 60% = 75%`
- Y: `0.5 * 80% + 0.5 * 50% = 65%`

The common-weight comparison favors X by 10 points. This answers a different question: the average of the within-game positive shares under equal game weights. It is not Steam's store rating or a causal effect of language.

If B has no Y sample, do not set it to zero. Either mark the original two-game comparison unavailable, or explicitly limit both languages to the matched subset A and report that only one of two preselected games is represented. Different weights or missing games require a separately labeled result. Counts should remain visible even when weights are fixed.

## 3. Where TubeText fits

For an authorized review research workflow, the [TubeText Steam Reviews Scraper input schema](https://apify.com/tubetext/steam-reviews-scraper/input-schema) documents game identifiers, one review-language selection, date limits, sort, review type and purchase options. The [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) lists optional `type`, `status`, `gameId`, `language`, `createdAt`, and `recommended` fields. Filter to successful review rows with valid recommendations, preserve missing data separately, and group the observed review rows by game and language outside the Actor. Its game summary's `totalReviews` concerns the chosen language; don't substitute it for the number of eligible captured reviews.

The weighting is a spreadsheet or offline analysis step, not an advertised built-in Actor calculation. This guide runs no Actor, collects no reviews, and makes no population, demand, revenue or accuracy claim. Apify product usage may incur charges; check current pricing before execution.

A useful report includes the matched-game list, raw counts, pooled rates, declared weights, common-weight rates, excluded games/cells, and the retained selection and capture settings. Use the findings to prioritize further localized investigation rather than treating the rates as evidence of why users did or did not buy a game.

*TubeText Labs · Synthetic educational example. No live execution.*
