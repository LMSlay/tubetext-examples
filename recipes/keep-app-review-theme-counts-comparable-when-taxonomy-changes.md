# Keep app-review theme trends comparable when the taxonomy changes

A weekly app-review briefing can report a sudden increase in checkout complaints even when the underlying user comments have not changed. The analyst may have broadened what counts as a checkout complaint.

A [public app-review analyser requirements document](https://github.com/aman2585/app-review-insights-analyser/blob/main/PRD.md#22-taxonomy-change-policy) identifies this problem and proposes reclassifying historical weeks when theme definitions change. This is a draft project specification, not evidence that its intended analyser was fully delivered.

## An example of a false jump

These are fictional review counts, not data about an actual app.

| Week | Classification rules | Payment complaints | Analysed reviews |
|---|---|---:|---:|
| Nov 30 | v1: charges and checkout failures grouped separately | 12 | 100 |
| Dec 7 | v2: both cases group under payment | 28 | 100 |

It is tempting to report 12% → 28%. But the two percentages have different definitions. If the earlier 100 retained reviews are reclassified under v2 and 26 match the broader theme, the comparable figures become 26% → 28%. This is a difference of 2 percentage points in the synthetic reviewed samples, not a change of 16 percentage points, and not proof of a change in user-wide incidence.

## Record the scope before classifying

[TubeText's App Reviews API](https://apify.com/tubetext/google-play-reviews-ai) documents public review text, dates, ratings, selected store and country/language inputs, with an optional English AI report. The report can help find candidates for investigation; the documentation does not promise that independently generated theme labels are a fixed, versioned taxonomy.

For a stable weekly analysis, keep the review sample, source/store, time window, requested filters and delivered count. If collecting from multiple stores, keep their coverage separate; a change in source mix can also move a percentage.

Give your downstream theme definitions a version. Record inclusion and exclusion rules and examples of ambiguous comments. Version the reviewer or automated classifier configuration, too. If permitted by the data policy, keep the minimum necessary historical evidence to allow a consistent reclassification; redact personal information in free text and developer replies before sharing with analysts or downstream tools. A missing reviewer name field does not guarantee that the text contains no personal data.

## Choose a comparison when rules change

- If the earlier sample is retained and permitted for reuse, apply the same current rules to both weeks. Recompute counts and denominators together. Keep the original published figures and note the revision.
- If the earlier evidence is unavailable, show a break in the chart or label the periods as not comparable. Do not translate old percentages mechanically into new themes.
- If one store's collection failed, retain that explicit incomplete condition rather than treating missing reviews as zero complaints.

A new theme count should help a product team find issues to investigate, not establish churn, crash rates, or customer satisfaction independently of the sample. For underlying review collection, check [current input and pricing](https://apify.com/tubetext/google-play-reviews-ai) before configuring a schedule. Review collection and optional AI processing are separate from a downstream taxonomy.

This worksheet is an illustrative analysis procedure, not a live Actor result, paid adoption evidence, or a claim of automated redaction or versioned classification inside TubeText.
