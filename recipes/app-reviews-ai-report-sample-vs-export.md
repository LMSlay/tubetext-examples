# Why a review export can be larger than its AI report sample

The number of exported review rows is not necessarily the number of reviews summarized by an AI report. The [TubeText App Reviews listing](https://apify.com/tubetext/google-play-reviews-ai) documents two separate outputs and says the optional report analyzes at most 300 recent reviews per app. A requested export of 500 is not proof that 500 came back, or that all returned rows were analyzed.

## Audit before putting a percentage in a slide

1. Count only returned review rows for that app and storefront. Keep app summaries, report rows and diagnostics out of the review count.
2. Read the report's scope alongside the export's filters. Record the actual report sample size only if you can verify it. “Up to 300” is a maximum, not the denominator of every report.
3. Decide whether the report counts review rows with a theme or counts individual complaint mentions. They are different units. Use an actual count over a matching set if quoting a share as a review statistic.

### Fictional example

You export 500 written reviews, and a separately verified report sample contains 300 of those reviews. You audit 45 review rows that mention crashes. That is **15% of the 300 reviewed rows**. Dividing by the 500 exported rows would yield 9%, but would wrongly treat the other 200 as reviewed and crash-free. If all you have is the report's qualitative summary or an estimated theme share, don't invent a numerator or denominator.

For an export-to-export comparison, see [compare capped review samples](compare-capped-google-play-review-samples.md). The report is a tool for finding themes in a sample, not a store-wide score or proof of crash incidence among users. The figures above are invented; no live reviews or Actor were used.
