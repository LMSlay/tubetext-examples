# Interpret video-ad frequency buckets before calling creative fatigue

**For performance teams:** a competitor's public ad appeared in ten captured records, while your own campaign report shows many users in the "2+" and "5+" reach buckets. Neither number alone tells you that the hook is exhausted.

This is a static educational example with invented campaigns and counts, not a live campaign report or an experiment result.

## 1. Preserve the reporting scope

Google Ads' [frequency distribution documentation](https://support.google.com/google-ads/answer/9936975?hl=en) describes cumulative thresholds of 1+, 2+, 3+, 4+, 5+ and 10+. One person may contribute to multiple thresholds; they are not separate groups of users. The distribution is available for date selections no longer than 31 days, subject to reporting availability. A different reach measurement may not exactly match 1+ (Google notes a possible 2% difference).

Record the campaign or video scope, selected dates, retrieval date, exact metric name, units and whether figures use modeled person reach or co-viewing. Google's [reach and frequency help](https://support.google.com/google-ads/answer/2472714?hl=en) explains its modeled audience measurement. Do not compare public library presence with private campaign exposures, or add unique user counts for overlapping days/campaigns. Use the appropriate authorized deduplicated report where available.

## 2. Convert one internally consistent cumulative example into bands

| Threshold | Synthetic cumulative users | Exclusive band | Users |
| --- | ---: | --- | ---: |
| 1+ | 1,000 | Exactly 1 | 350 |
| 2+ | 650 | Exactly 2 | 250 |
| 3+ | 400 | Exactly 3 | 180 |
| 4+ | 220 | Exactly 4 | 120 |
| 5+ | 100 | 5–9 | 80 |
| 10+ | 20 | 10 or more | 20 |

For the first five rows, subtract the next cumulative threshold from the current one. Keep the final tail as an open-ended band. Exclusive bands sum to 1,000. Summing the cumulative columns would instead count 2,390 users-with-multiplicity; it is not unique reach. The 5+ share for this example is 100/1,000 = 10%, and the 10+ share is 20/1,000 = 2%.

The counts alone cannot recover an exact mean: the 5–9 group may have different individual values, and the 10+ group has no upper endpoint. For these idealized integer person counts, assigning the minimum in every band gives a lower bound of 2,470 exposures, or 2.47 per reached person. That is a mathematical bound for the fixture, not a replacement for the platform's impressions or modeled frequency. Reported values may be estimates, rounded, or suppressed. If they are absent, non-monotonic or incompatible in scope, flag the discrepancy and obtain a matching report; do not clip negative differences and pretend that a complete distribution was recovered.

## 3. Same average, different concentration

Another exact synthetic comparison:

- Campaign A: 500 reached people saw the ad twice, and 500 saw it three times.
- Campaign B: 750 reached people saw it once, and 250 saw it seven times.

Each has 1,000 reached people and 2,500 person exposures (mean 2.5). Yet A has no 5+ exposure group; B has 250 people in that group (25%). This is why a mean doesn't establish concentration or fatigue.

Do not assume a weekly cap is equivalent to the reported distribution ceiling. Google describes differences involving browser/device identifiers and the reporting window relative to cap intervals. A two-week reporting period with a weekly cap can cover more than one capping period. A discrepancy warrants a scope/configuration review, not a claim of a broken cap.

For the 7-day and 30-day rolling metrics, the end date and lookback interval differ from a selected-range distribution. Google's [rolling-frequency help](https://support.google.com/google-ads/answer/9507337?hl=en) explains that a multi-day selection aggregates the numerator and denominator of each day's lookback window. Those overlapping measurements must not be reported as an unduplicated audience across the whole date range.

## 4. Take the finding into creative QA

Use a version-level content inventory to mark hook, offer, proof, opening timestamp and CTA. For your own authorized campaigns, align creative revision, delivery period, country, placement, objective, budget/bidding context and attribution window with the applicable frequency report and performance metrics. An increased concentration at high frequency, accompanied by changes in a matched performance metric, can motivate a controlled refresh test. It does not establish that the content caused the change. Maintain a comparison group/period and keep unrelated offer or targeting changes explicit. Where counts or attributed outcomes are unavailable, report unknown.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents creative analysis (hooks, angles, offers, script, shots and CTAs) from public ad records or supplied videos. Its [public output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) supports the content side of the worksheet; it does not provide competitor frequency-cap settings, authorized advertiser reach distributions, causal fatigue attribution, or validated return on ad spend. Match private owner reports only within an authorized workspace; do not publish audience or account data.

Sources checked December 28, 2026: [Google Ads frequency distribution](https://support.google.com/google-ads/answer/9936975?hl=en), [rolling frequency](https://support.google.com/google-ads/answer/9507337?hl=en), [reach methodology](https://support.google.com/google-ads/answer/2472714?hl=en), [TubeText schema](https://apify.com/tubetext/video-ad-analyzer/output-schema). No Actor execution or actual campaign data was used.
