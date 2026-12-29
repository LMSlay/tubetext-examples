# Compare original and lifecycle-adjusted conversion value in Google Ads

A creative may appear to have better return on ad spend (ROAS) simply because the advertiser assigns additional value to new customers. That extra value is useful for bidding but is not the same as money collected from their first purchase.

Google Ads' customer lifecycle configuration documentation explains that the conversion-value reporting column combines the underlying purchase value with configured segment adjustments. Its measurement documentation provides an **Original conv. value** column for the amount before value-rule and lifecycle adjustments, and new-customer lifetime-value columns for additional acquisition value.

## Two fictional creative cohorts

Assume both reports contain only the same type of purchase conversion with aligned attribution, currency and date window. Assume the original conversion signal is order revenue and no other value adjustment applies.

| Cohort | Ad spend | Original conversion value | Extra new-customer value | Adjusted conversion value |
| --- | ---: | ---: | ---: | ---: |
| A | $200 | $400 | $200 | $600 |
| B | $200 | $500 | $0 | $500 |

Suppose A has eight qualifying new-customer purchases and the configured increment is $25 each. That explains the extra $200. On adjusted value A appears to win (3.0× versus 2.5×), but on the underlying purchase signal B wins (2.5× versus 2.0×). Neither calculation by itself measures profit or future retained revenue.

## Keep the two measurement uses separate

- Export the original conversion value and adjusted conversion value, with applicable lifecycle/value-rule definitions and their effective dates. Don't reconstruct the original from a lifetime-value estimate when other adjustments may be in the report.
- Record customer classification and unknowns. Follow the current documentation for campaign eligibility, purchase conversion reporting, and the distinction between primary conversions and all conversions.
- Reconcile original purchase signals to authorized order records, net refunds, cost of goods and payment/fulfillment costs. A reported original conversion value may itself be an estimate or profit-based signal rather than billed revenue.
- Evaluate long-term value separately through actual customer cohorts. Do not treat a bidding premium as cash, or the difference between two differently configured reports as evidence of incremental creative performance.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) provides observed hooks, offers, script and creative structure for supported video ads. Use that information to label your creative cohorts; it cannot retrieve competitors' private purchase values, lifecycle settings, ad spend or ROAS. The table is fictional and twelve arithmetic checks passed, not a live campaign, attribution experiment or Actor run.

Sources: [Google Ads lifecycle configuration, step 2](https://support.google.com/google-ads/answer/16090064?hl=en) and [Google Ads lifecycle measurement](https://support.google.com/google-ads/answer/15597581?hl=en).
