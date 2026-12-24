# Why did Reel retention fall when reach expanded? Separate the audience mix from the opening hook

A creator may see a strong first hour followed by worse short-view retention. That is a useful diagnostic signal, not proof that Instagram throttled the post or delivered it to the wrong audience. The same aggregate change can arise from different audience composition, lower retention within the same audience, measurement delays, or several factors together.

## 1. Keep two distinct data layers

For videos you have permission to analyze, the [TubeText Instagram Reels Transcript API](https://apify.com/tubetext/instagram-reels-transcript/output-schema) documents `shortcode`, `url`, `postedAt`, `durationSeconds`, `caption`, `hook`, `transcript`, and optional `onScreenText`. Use the public content layer to label opening claims, topics and script structure. The opening line represents approximately the first three seconds; it is not a first-frame visual measurement or proof of the actual viewer drop-off. Public `playCount` and `followerCount` are described for profile inputs and may be absent. A reused result can have an older `cachedAt` snapshot. Listing completion is scoped to the requested limit or date cutoff.

Keep owner-authorized Instagram Insights separately, with the original metric ID, source, observation time in UTC, period, population definition, numerator and denominator if available. Keep organic and promoted statistics distinct. Use a stable Reel ID or verified exact permalink to join the tables; do not join solely by caption.

The [Instagram Media Insights reference](https://developers.facebook.com/documentation/instagram-platform/reference/instagram-media/insights) distinguishes repeated views, unique reach estimates and initial-view-based three-second skip rate. For that endpoint, results are lifetime metrics and can be delayed up to 48 hours; unavailable metrics are not zero. The documented breakdowns do **not** establish follower/non-follower skip rate availability. Use an authorized creator export only if it actually contains these matched counts. Otherwise record the cohort as unknown.

## 2. Worked example: synthetic counts, not Instagram data

Suppose an authorized export provided eligible initial starts and successful three-second outcomes for each separate interval, classified consistently at the time of the start:

| Interval | Follower starts / kept watching | Non-follower starts / kept watching | Combined |
| --- | ---: | ---: | ---: |
| A | 700 / 560 (80%) | 300 / 120 (40%) | 680/1,000 = 68% |
| B | 100 / 80 (80%) | 900 / 360 (40%) | 440/1,000 = 44% |

The interval rate fell 24 percentage points, while the two within-cohort rates are unchanged. The cumulative A+B rate is 1,120/2,000 = 56%, not 44%. At A's fixed 70/30 weighting, B would still produce 68%. A shift in audience composition is sufficient to account for this example, but this does not prove why distribution occurred.

Alternative interval C: 700 follower starts with 420 kept, and 300 non-follower starts with 90 kept. The combined rate is 51%, even though the audience proportions match A. Here both within-cohort rates fell. Investigate the content and measurement context before attributing the difference to the platform or the hook.

## 3. Acceptance checklist

- Compare the same metric and measurement surface, media ID, time window, distribution type and eligible denominator. Public play counts and reach are not eligible initial starts.
- When using cumulative snapshots, calculate interval counts only if the same additive numerator and denominator can be subtracted consistently, with no revision or reclassification. Do not subtract already-computed percentages. Do not subtract unique reach to estimate a disjoint interval audience.
- If the counts or population labels are missing, report the aggregate change but leave the decomposition unknown. A zero denominator or numerator greater than its denominator is not a valid rate.
- Compare the content itself: label the opening promise, manually inspect the first frame and the five seconds preceding an observed drop, and check whether the promised payoff arrives. A transcript gives a content hypothesis, not causal retention attribution.
- Use matched post age and format for the next creative comparison. Keep [Trial Reels](https://about.fb.com/news/2024/12/trial-reels-try-content-non-followers-first-see-what-perfoms-best/) separate from ordinary Reels because their distribution mechanics differ.
- Report observed counts, pending/delayed metrics and alternative explanations, rather than claiming an algorithm adjustment or declaring a winner based on one video.

A useful output is a two-layer review sheet for a creator's own media: content features and their provenance, then separately sourced owner-authorized outcomes. Do not try to recover another account's private Insights from public data. [Iconosquare's documentation](https://support.iconosquare.com/can-i-access-competitors-insights-data) also explains the limits on competitor reach and demographics.

This is a static worked example. Eight synthetic arithmetic and validity assertions were checked locally; no live creator account, Actor execution, video content, or advertising result was tested. The example is not a claim of retention improvement or a recommendation-system explanation.
