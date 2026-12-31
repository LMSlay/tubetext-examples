# Reconcile overlapping TikTok Custom Conversions before comparing creative CPA

A video can look persuasive without producing the outcome your campaign optimizes for. Even an authorized Ads Manager export can give the wrong CPA if you add overlapping conversion-rule rows. Keep the creative evidence and the measured outcomes in separate tables.

## Read the reporting scope first

TikTok's [Custom Conversion reporting help](https://ads.tiktok.com/resources/help/article/how-to-view-custom-conversion-reporting) distinguishes outcome events used for optimization from the union of attributed events matching applicable custom rules. Individual rule rows may overlap; the aggregate count and value remove that overlap. A click can lead to several qualifying events, so a click-based custom conversion rate can be above 100%. Events Manager includes events not attributable to advertising, and reporting views can update at different times.

[Rule creation](https://ads.tiktok.com/resources/help/article/how-to-create-a-custom-conversion) permits up to ten conditions combined with AND; changing the conditions requires a new rule. Keep rule IDs and definitions, not only display names. [Eligibility and limitations](https://ads.tiktok.com/resources/help/article/about-custom-conversion?lang=en) describe web/app support, no offline/CRM support and no split-test or lift measurement support at present. The feature may not be visible in every account.

## Synthetic example: one ad, two overlapping rules

Assume the same account, reporting period, attribution settings and currency, with $60 spend and two clicks. Rule N matches new-customer purchases and rule H matches purchases above $100. This is an illustrative dataset, not a real campaign or a promise of API event-level export.

| Event | Attributed click | Purchase value | New customer | High value |
|---|---|---:|---|---|
| A | 1 | $150 | yes | yes |
| B | 1 | $60 | yes | no |
| C | 2 | $120 | no | yes |
| D | 2 | $40 | no | no |
| E | not ad-attributed | $80 | yes | no |

| Scope | Count | Value |
|---|---:|---:|
| Rule N | 2 | $210 |
| Rule H | 2 | $270 |
| Incorrect sum of rule rows | 4 | $480 |
| Deduplicated attributed custom conversions (A, B, C) | 3 | $330 |
| All attributed purchases (A–D) | 4 | $370 |

For the custom aggregate, CPA = $60 / 3 = $20; mechanically adding rule counts would claim $15. Click-based custom conversion rate = 3 / 2 = 150%, not unique-customer conversion probability. The ordinary purchase CPA also happens to be $15 here, but it answers a different question. The events received by Events Manager can include E too: four distinct events match N or H there.

Without authorized event-level evidence, the overlap is not inferable from individual totals alone. Use the platform's aggregate at the same scope, not an invented deduplicated count or value. No conversions means CPA is undefined, not free.

## Put this into an ad review

- Export individual rule IDs and the aggregate separately; record account, campaign/ad group/ad ID, reporting period/time zone, attribution window, optimization event, currency, snapshot time and spend from matching scope. Don't multiply spend by the number of rule rows.
- Compare creatives on the same selected outcome and comparable reporting cohorts; allow for reporting lag and changes of rule ID. Do not join across platforms using display names or mix direct/engaged-view attribution settings.
- Use [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) on authorized video references (including supplied TikTok video links where supported by its public [input](https://apify.com/tubetext/video-ad-analyzer/input-schema)). Its [output](https://apify.com/tubetext/video-ad-analyzer/output-schema) exposes hook, angle, offer, CTA and shot information. Use an independently verified association to your own ad ID/revision. Exclude unsuccessful rows and optional batch summaries from per-ad comparisons. No private ad-account conversions, rule overlap, spend or ROAS are proven by the public creative analysis.
- Keep unmatched creatives and missing performance distinct from zero conversion results. A hypothesis about a hook isn't a measured causal lift.

Checked December 31, 2026. The table above is static and synthetic; no advertiser account, Actor run, or real conversion data was used.
