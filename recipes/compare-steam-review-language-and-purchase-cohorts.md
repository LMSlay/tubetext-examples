# Compare Steam review languages without mistaking a mix change for a quality change

Suppose a patch report shows fewer positive reviews overall. Before calling the patch a failure, check whether the report sampled different languages or purchase groups before and after.

| Language | Before: positive / sampled | After: positive / sampled |
| --- | ---: | ---: |
| English | 90 / 100 (90%) | 19 / 20 (95%) |
| Spanish | 12 / 20 (60%) | 70 / 100 (70%) |
| Combined sample | 102 / 120 (85%) | 89 / 120 (74.2%) |

This made-up example improves within both languages but looks worse overall because the sample mix changed. The combined figure is correct for the rows shown; it is not proof the patch worsened sentiment. Neither figure is the official Steam review score.

1. Compare the same app ID, time-window length and published filters. For each language, show positive, negative and total sampled rows. A small or capped sample is not the whole player population. Language is not country.
2. Keep purchase cohorts aligned. The [current Steamworks review API docs](https://partner.steamgames.com/doc/webapi/IUserReviewsService#GetAppReviews) separate purchase channel from the reviewer's free-copy disclosure and refund status. A non-Steam purchase can be a paid key from elsewhere; free-copy disclosure is not a purchase-channel substitute. Do not infer sales or refund rates from review rows. Check the API documentation before adopting old examples.
3. Put the storefront score in a separate column with its visible language and time-window label. [Valve's language-score announcement](https://steamcommunity.com/app/593110/eventcomments/615423851387504019/) explains that some games can show language-specific scores. [Valve's review rules](https://partner.steamgames.com/doc/store/reviews) also distinguish reviews visible as feedback from reviews included in the score.
4. If the comparison needs a single stable-mix metric, choose weights in advance and publish them. Giving the two synthetic languages equal weight yields 75% before and 82.5% after. Label that number a custom sample metric. If a cohort is absent, report the gap rather than replacing it with zero.

[TubeText's Steam Reviews input documentation](https://apify.com/tubetext/steam-reviews-scraper/input-schema) lists a review-language selector, a cap and a sort order. Set and document these explicitly. If your export does not show the purchase cohort you need, label purchase coverage unknown; do not assume the Actor mirrors Valve's defaults. This example is synthetic: no Actor run, endpoint migration check or store-score reconciliation was performed.
