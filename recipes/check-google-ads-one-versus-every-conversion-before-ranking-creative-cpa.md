# Check Google Ads One versus Every conversion before ranking creative CPA

Two cuts of the same video can appear to have different acquisition costs if the reports count the same kind of conversion differently. Audit the measurement contract before attributing a change to the hook, offer or CTA.

## Conversion counting is per action

Google Ads provides two count settings for many conversion actions. **Every** counts separate qualifying conversions arising from an interaction; **One** limits the reported count for the action per interaction (for example, one lead after a click). It is not a unique-person identifier across interactions, channels or actions. A setting change applies prospectively, rather than recalculating all historical results.

Purchase events and lead events may use different settings; do not combine these as customer acquisitions. Verify attribution, reporting column, goal inclusion, window, reporting time basis, and count setting at the time the conversions were recorded. Google Analytics-managed attribution may require inspecting the corresponding GA setting. For actual revenue reconcile distinct authorized paid orders separately.

## Synthetic example: reversal without a creative win

Assume all conversions below are eligible, complete, fully attributed to one interaction, on one action, with comparable standard click-based tracking. The two cuts receive equal spend; the events and converted interactions are supplied explicitly to make the comparison reproducible.

| | Cut A | Cut B |
|---|---:|---:|
| Spend | $600 | $600 |
| Interactions leading to one or more conversions | 40 | 50 |
| Eligible individual conversion events | 80 | 60 |
| Originally reported count setting | Every | One |
| Originally reported conversions | 80 | 50 |
| Reported cost per conversion | $7.50 | $12.00 |
| If measured using One on both (illustration) | $15.00 | $12.00 |
| If measured using Every on both (illustration) | $7.50 | $10.00 |

The report ranking is misleading: A looks cheaper with mixed definitions, B is cheaper under the common One definition, and A is cheaper under the common Every definition. The appropriate denominator depends on the business question. Two interactions from one customer could still count twice under One. Equal spend does not prove an experiment is randomized, and neither denominator proves incremental sales.

For this synthetic population the event-to-converted-interaction ratios are 2 and 1.2. In compatible circumstances Google's diagnostic repeat rate may help estimate how counts might differ across settings. It is not a general reconstruction formula. Google notes that the diagnostic denominator covers standard cookie-based interactions; accounts with significant YouTube, Demand Gen, or privacy-safe wbraid traffic may show high repeat rates even if customers convert once. Do not multiply such a report by repeat rate, infer duplicate purchases, or assume that the diagnostic issue inflated reported conversions or changed bidding.

## Creative audit workflow

1. Save the source creative ID and revision, summarize what actually changed in the first seconds, offer and CTA, and attach the relevant video evidence.
2. Capture conversion action identifier, count setting and effective dates, eligible interaction and attribution settings, date basis, source/report column, and spend for each comparison window. Mark unknown fields unknown; split periods around changed settings instead of retroactively reclassifying.
3. Compare cost per conversion only with compatible definitions, conversion maturity and scope. If the authorized data lacks eligible events or converted interactions, do not fabricate an aligned denominator. If the count is zero or unknown, do not print a numeric CPA.
4. Where legitimate revenue matters, compare paid transactions, refunds, acquisition costs and margin separately; a repeat diagnostic does not measure customer lifetime value. Confirm real outcome improvements in a properly scoped test before reallocating spend.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) can organize hook, angle, offer, CTA, script and shot evidence from accessible public creative or supplied ad video links. Treat AI interpretations as drafts to check against the clip. It cannot infer competitor conversion count settings, private performance, paid-order identity or causal attribution. Use your own authorized ad exports for the second half of the workflow. The table is fictional arithmetic, not a live campaign or Actor run.

## Sources (checked 2026-12-31)

- [Google Ads: conversion counting, repeat rate caveat and prospective changes](https://support.google.com/google-ads/answer/3438531?hl=en)
- [Google Ads: interpreting conversion report columns](https://support.google.com/google-ads/answer/6270625?hl=en)
- [TubeText Video Ad Analyzer documentation](https://apify.com/tubetext/video-ad-analyzer)
