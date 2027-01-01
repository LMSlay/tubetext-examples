# Avoid double-counting Google Play store listing visitors across days

A weekly sum of daily visitor rows measures daily audience occurrences, not necessarily distinct people in the week. This matters when evaluating an ASO change or comparing public review themes with store performance.

## Choose the metric and report generation first

Google's [store performance help](https://support.google.com/googleplay/android-developer/answer/9859173) describes a visitor count deduplicated within a day and dimension. A repeat visit from the same source that day does not add another visitor, while visits through two different sources can count separately. The same help documents the 2026 shift of listing performance towards button clicks, rather than completed installations. Actual acquisitions are separate outcomes available in other Play Console reports.

Google's [monthly report documentation](https://support.google.com/googleplay/android-developer/answer/6135870?p=stats_export) explicitly warns about daily sums exceeding deduplicated weekly or monthly cohorts in the **retired** Retained Installers and Buyers exports. The newer Store Performance export uses daily rows with country or traffic-source breakdowns. Do not assume the old cohort view/export is still offered or that the current report supplies a cross-day person identifier.

## Synthetic fixture: daily counts versus weekly reach

The letters below are imaginary people, not a Play Console export. Assume none has the app installed at the beginning of each visit. For clarity there is one listing and one source.

| Day | Eligible visitors | Distinct that day |
|---|---|---:|
| Mon | A, B, C | 3 |
| Tue | B, C, D | 3 |
| Wed | A, D, E | 3 |
| Thu–Sun | no visits | 0 |
| Sum of daily rows | | 9 |
| Unique people across the week (known only in fixture) | A, B, C, D, E | 5 |

A dashboard labeling 9 as weekly unique people overstates fixture reach by 80%. Even a 9-row occurrence count cannot reveal whether the actual weekly total is 3, 5 or 9 without overlap evidence. If the real rows are complete, from the exact same listing/source population and represent eligible daily distinct users, the weekly union lies between the largest daily count and their sum (3–9 here); neither bound is an estimate of exact reach.

Now suppose A also reaches the listing twice by a direct link on Monday. A is counted once in the direct-source row and once in the original source row, so the sum of those two source counts is 4, but the underlying Monday people are still 3. Country and traffic-source exports are alternative breakdowns: appending both exports and summing their counts would not create new audiences.

If the illustrative weekly distinct count of successful acquisitions were 2, dividing by the fixture's 5 distinct visitors would yield 40%; dividing by 9 would yield 22.22%. This calculation is an illustrative matched-cohort ratio, **not** a claim that a current Play Console CTR or conversion report uses either denominator. Use the platform-defined numerator and denominator from a matched report, especially after the change from installs to button-click metrics.

## Export and reconciliation checklist

- [ ] Record package name, report period and report generation.
- [ ] Distinguish reporting date from data retrieval time.
- [ ] Preserve the original per-day fields and dimensions.
- [ ] Confirm whether the row is a subtotal or a breakdown.
- [ ] Do not add parallel country and traffic-source CSVs together.
- [ ] Keep low-volume grouped categories; do not invent the constituent search terms.
- [ ] Label summed daily visitor counts as daily visitor occurrences.
- [ ] Do not call a cross-source sum unique people.
- [ ] Obtain a period-level deduplicated visitor measure from an authorized source if it exists.
- [ ] If not available, show the daily sum and mark period-unique reach unknown.
- [ ] Confirm the numerator is installs/acquisitions or clicks, not both.
- [ ] Use matching date, traffic source, listing and eligibility for a rate.
- [ ] Do not average daily percentages without their denominators.
- [ ] Keep public review sampling separate from private conversion data.
- [ ] Never interpret more reviews or more clicks as new paying users without evidence.

## Pair with public feedback, not inferred attribution

Use a separately retrieved public feedback table to identify the version, language, and recurring complaint or praise behind a product decision. [TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) documents review text, rating, dates, helpful votes, version and developer replies when provided. It does not provide the private Play Console visitor identities, click history, cohort overlap, acquisition attribution or paid-user ledger. Do not join review records to individual listing visitors. Compare aggregated trends over matched intervals, where available, and report missing coverage explicitly.

This is a static arithmetic and reporting example. No real Play Console account, Actor, export, AI analysis, ad or paid conversion was run. It does not establish product impact or revenue.
