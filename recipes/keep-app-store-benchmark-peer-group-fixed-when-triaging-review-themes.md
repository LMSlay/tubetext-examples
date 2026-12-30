# Keep App Store benchmark peer groups fixed when triaging review themes

Your app can improve its crash rate while appearing to fall further behind a different benchmark group. A public-review tally tells you what sampled reviewers describe, not how often app sessions crash. Keep all three comparisons separate.

## 1. Record the scope of the official benchmark

In your authorized App Store Connect account, open Analytics and Benchmarks. For each observation, record the app, week, metric, business model, category or subcategory, download-volume selection, chosen percentile and observation date. The default group may differ from another group selected for a trend view. The trend view initially shows 26 weeks; check the period before comparing.

Apple reports aggregate percentiles (25th, 50th and 75th). It uses privacy-preserving noise and withholds small groups; app usage data is based on users who opted to share it. Read the values directionally, not as exact ranks of individual competitors. If a narrow group is unavailable, label that result unavailable. A broader group is a new comparison, not an imputation of the old one. Apple's [benchmark documentation](https://developer.apple.com/help/app-store-connect-analytics/benchmarks/peer-group-benchmarks/) defines crash rate as crashes per session.

## 2. Worked example (fictional values, not a live report)

| Metric | Week A | Week B |
|---|---:|---:|
| Own crashes | 420 | 380 |
| Own sessions | 20,000 | 20,000 |
| Own crash rate | 2.1% | 1.9% |
| Peer median, comparable group | 1.8% | 1.7% |
| Peer median, newly selected group | unavailable | 1.2% |
| Gap against comparable median | +0.3 pp | +0.2 pp |

The app's crash rate decreases 0.2 percentage points. Lower is better for this metric. Against the original comparison scope, the gap narrows by 0.1 pp. If Week B instead uses the newly selected group's 1.2% median, its gap is 0.7 pp. Comparing that gap to Week A's 0.3 pp makes it appear that the app deteriorated by 0.4 pp relative to peers. The conclusion mixes different groups and is not valid. Even a matched group can change in composition and reported estimates from week to week; the numbers alone do not prove a release caused the change.

## 3. Maintain a second table for written-review evidence

For the same app and review windows, use a lawfully obtained, authorized review export. Retain storefront, source, review ID where available, written text, rating, observed date and reported app version. Use a stable theme definition and record the number of eligible reviewed rows and any incomplete coverage. For example, a crash theme means an explicit app termination instead of a generic complaint about freezing. Keep uncertain and mixed symptoms separate; do not guess a device or a root cause.

| Fictional written-review sample | Week A | Week B |
|---|---:|---:|
| Unique eligible written rows | 100 | 80 |
| Explicit crash-theme rows | 15 | 12 |
| Theme share of sample | 15% | 15% |

These shares are unchanged. Neither is equivalent to the official crash rate, and dividing 12 review rows by 20,000 sessions does not calculate a crash rate. A single review can describe several incidents, and a session can crash without generating a review. No population-level review incidence or peer crash count follows from this table.

[TubeText App Reviews API input reference](https://apify.com/tubetext/google-play-reviews-ai/input-schema) describes app IDs or links, storefront, date cutoff, written review fields and optional AI insights. The public iOS documentation is internally inconsistent: the input describes a limited historical feed, but the [listing FAQ](https://apify.com/tubetext/google-play-reviews-ai) also says iOS coverage is unavailable in this version. Do not rely on iOS collection until the actual source coverage is verified; use your existing authorized App Store Connect review export or other authorized data instead. Apply the ending date downstream and preserve missingness; use only sources and access methods for which you have permission, consistent with platform terms. This public-review data schema does not supply private App Store Connect benchmark values, underlying sessions or another app's private telemetry.

## 4. Decide what to investigate

- If own crash rate improves and a comparable peer gap narrows, prioritize reproducing the remaining specific reported symptoms rather than attributing a deterioration to the selected benchmark change.
- If a benchmark is suppressed, leave it blank and separately evaluate the review evidence and your own authorized diagnostics.
- Compare release/version, period and platform coverage in the app owner's own incident telemetry before declaring a fix. Do not attribute a change in retention, purchases or net proceeds to review sentiment alone.

The example is a static reconciliation with fictional data, not an Actor run, a live Apple report, competitor telemetry or a proof of commercial impact.
