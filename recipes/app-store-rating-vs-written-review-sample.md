# App Store and Google Play: a displayed rating and a review sample answer different questions

Use the storefront rating to describe what a visitor saw. Use a matched sample of written reviews to find concrete problems worth investigating. Do not use one as the denominator for the other.

| Observation | What it describes | What it does not establish |
| --- | --- | --- |
| Apple App Store overview rating | A summary rating for the selected storefront. Apple allows a reset when releasing a new version; earlier written reviews can remain visible. | The mean of visible written reviews, or whether an old issue persists. |
| Google Play displayed rating | A score weighted toward more recent ratings, per Google. The developer's lifetime average is a separate metric. | The unweighted average of whatever written reviews you exported. |
| A batch of public written reviews | Text visible for your chosen store, country, language setting, sort and coverage. | The rate of a problem across all installs, ratings, or even all written reviews. |

Sources: [Apple's rating rules](https://developer.apple.com/app-store/ratings-and-reviews/), [Apple's reset behavior](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/reset-an-app-overview-rating/), and [Google's Play Console rating guide](https://support.google.com/googleplay/android-developer/answer/138230).

## A fictional comparison

On one day a storefront shows 4.7. Your capped sample has 40 written reviews, eight mentioning login. The defensible result is **8 of 40 sampled written reviews mentioned login**. If you deliberately fetched only one- and two-star reviews, say that too. The fraction isn't the percentage of reviewers, users, or installs who had login problems. A competing app with fewer available reviews or a different collection window is not a like-for-like ranking.

Write down the store, app ID, storefront, displayed rating and observation time. Record the language setting, date range, sort, cap, and number of usable text rows separately. Compare matching cohorts; if dates, versions or market coverage are unknown, say so. Treat AI or storefront-generated summaries as ways to find themes, not as replacement counts. Check quoted evidence against the original review before publication.

[TubeText's public App Store and Google Play review export](https://apify.com/tubetext/google-play-reviews-ai) documents app summary and review output options separately; its [input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema) lists different market and language controls. The language input is Google Play only, and an Apple App Store link's country overrides the separate country setting. Check [pricing](https://apify.com/tubetext/google-play-reviews-ai/pricing) before running. This example is synthetic; no actual stores or Actor runs were measured.
