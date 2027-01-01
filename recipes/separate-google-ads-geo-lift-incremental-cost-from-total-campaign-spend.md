# Separate Google Ads geo-lift incremental cost from total campaign spend

A geographic lift study can compare a change in advertising spend to an existing baseline. Its denominator is the experiment's incremental cost, not necessarily all campaign spend. Even a positive incremental revenue return does not establish incremental profit.

[Google Ads geo-based Conversion Lift reporting](https://support.google.com/google-ads/answer/14102986?hl=en) defines iROAS using incremental conversion value divided by incremental cost. The latter reflects the difference in cost between treatment and control within the experiment. The report includes uncertainty and may include a cooldown measurement period. In contrast, [user-based Conversion Lift reporting](https://support.google.com/google-ads/answer/14102450?hl=en) describes iCPA and iROAS using total ad spend. Keep the study type and denominator intact rather than translating one formula into the other.

## Worked comparison using hypothetical study aggregates

Assume two independent, mature geographic studies with comparable currencies and period definitions. The example contains already-aligned fictional treatment costs and counterfactual control costs, and already-estimated conversion-value lift. It is not an estimator for raw geographic data; official methods may use different models, matching or adjustments.

| Study result | A | B |
| --- | ---: | ---: |
| Treatment total cost | $10,000 | $8,000 |
| Aligned control cost | $8,000 | $4,000 |
| Incremental ad cost | $2,000 | $4,000 |
| Incremental conversion value | $4,400 | $7,000 |
| Geo iROAS | 2.20 | 1.75 |
| Value divided by full treatment cost (wrong geo denominator) | 0.44 | 0.875 |

A has the higher geo iROAS, even though the mistaken full-treatment-spend ratio ranks B higher. Neither is a statement about the existing baseline campaign's overall ROAS.

Now explicitly assume converted value is incremental net sales after returns and discounts, and the contribution margin **before incremental advertising** is 40% in A and 70% in B. All other incremental costs are assumed included in those margins.

| Profit calculation | A | B |
| --- | ---: | ---: |
| Incremental contribution before incremental advertising | $1,760 | $4,900 |
| Less incremental ad cost | $2,000 | $4,000 |
| Modeled incremental contribution after advertising | −$240 | +$900 |
| Revenue iROAS needed to cover incremental advertising | 2.50 | 1.43 (rounded) |

Break-even iROAS is 1 divided by the positive contribution margin under these assumptions. A's higher revenue iROAS is not the better contribution result. If conversion value is instead an assigned lead score, a bid-adjusted value or gross revenue before refunds, the profit calculation cannot be justified without business records. Additional fixed costs, fees and uncertainty may affect actual net profit.

## Keep uncertainty and creative evidence distinct

A hypothetical iROAS interval of 1.3–3.0 for A would cross the modeled contribution break-even 2.5. The point estimate alone cannot resolve profitability. If incremental cost is zero or negative, do not interpret the above positive-spend break-even formula or invent a finite positive iROAS from a zero denominator. Report the estimate and scope rather than converting missing or inconclusive experiment data into zero lift.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/output-schema) describes structured analysis of the hook, angle, offer, script and CTA for supplied authorized material. Use those features to document the creative inside a study or design a later hypothesis. They do not supply the private study assignment, incremental conversion value, cost split, confidence interval or profit.

Record the experiment identifier, treatment and baseline scope, study type, test/cooldown dates, conversion action and value definition, incremental cost, value and uncertainty before comparing results. If multiple campaign elements changed, do not attribute the result to the creative alone. Use approved aggregate business records for contribution costs; no personal or private conversion data is needed in a public worksheet.

This is an educational example with invented numbers. No ads, experiments, provider accounts, live Actor or spend were accessed, run or changed.
