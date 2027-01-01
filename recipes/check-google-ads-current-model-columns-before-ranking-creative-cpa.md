# Check Google Ads current-model columns before ranking creative CPA

An attributed conversion can move between campaigns when the attribution model changes, even when the underlying customer actions are unchanged. Keep the creative observation separate from measurement and compare like-for-like attribution columns before interpreting a shift in cost per attributed action.

## Put the historic figures on a common basis

Google's [attribution model documentation](https://support.google.com/google-ads/answer/6259715?hl=en) explains that a model change applies to future reporting in the usual conversion columns. The optional current-model columns provide a retrospective view of eligible historical data under the selected model. The standard and current-model figures are alternative views of conversion credit, not additive counts.

Attribution settings apply at the conversion-action level. The current-model conversion columns omit non-primary actions and include cross-device conversions by default. Some data, such as certain campaigns billed on conversions, does not respond to the model selection. The [attribution reports documentation](https://support.google.com/google-ads/answer/1722023) also describes coverage and timing differences between attribution reports and ordinary campaign reporting. Do not force unmatched report totals to reconcile by assigning missing credit to a creative.

The [model change guidance](https://support.google.com/google-ads/answer/9203352?hl=en) notes that non-last-click allocation can produce fractional reported conversions and change reporting lag. A change in the measured CPA does not on its own establish new orders, improved creative quality, or causal uplift.

## Synthetic example with the same underlying outcomes

Suppose campaigns A and B each spent $300 during a mature observation period. Assume there is one fixed primary action, all 30 actions are eligible for both modeled views, and all interactions are inside the matched reporting scope. Each campaign has one creative in this fictional example; a real campaign containing multiple creatives cannot be split into creative results simply by attaching the campaign CPA to each ad.

There were 10 A-only paths, 5 B-only paths and 15 paths involving A followed by B. Under a last-click view, A receives 10 credits and B receives 20. Suppose a second attribution view gives A an aggregate 6.5 credits and B 8.5 credits for the 15 shared paths. This allocation is invented; it is not a prediction of Google's data-driven model or a reconstruction of private tracking data.

| Campaign | Spend | Last-click credits | Last-click CPA | Alternative credits | Alternative CPA |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | $300 | 10 | $30.00 | 16.5 | $18.18 |
| B | $300 | 20 | $15.00 | 13.5 | $22.22 |
| Total | $600 | 30 | $20.00 | 30 | $20.00 |

The ranking flips from B to A, but the hypothetical total is still 30 actions and $600 of spend. Do not add 16.5 and 10 as if A produced 26.5 actions. Do not round credits before calculating cost. The combined CPA uses summed costs divided by summed credits, not an unweighted average of the two line-item CPAs.

In a real report totals may differ owing to scope, eligibility, conversion lag and report coverage, so the 30-credit reconciliation is a controlled example, not a universal platform rule. If the historical common-model data is missing, mark the comparison incomplete. Independently reconcile actual purchases with the authorized CRM or payment records and measure incrementality separately.

## Audit checklist

1. Preserve the original report export, extraction time and attribution setting.
2. Record each action's primary/secondary status and conversion definition.
3. Match the account, campaign/ad group/ad scope, currency and period.
4. Verify reporting-date basis and attribution maturity.
5. Identify the selected model and the effective change date.
6. Obtain the appropriate historic current-model columns when available.
7. Record which campaigns or actions are outside modeled coverage.
8. Check cross-device inclusion and other report-scope differences.
9. Treat standard and current-model credits as alternative views.
10. Keep fractional credits at their available precision.
11. Calculate the matched cost-to-credit ratio; zero or missing credit gives no finite CPA.
12. Aggregate costs and credits before computing the overall ratio.
13. Keep the creative mapping at the actual reporting grain and exact revision.
14. Validate customer outcomes separately; a reallocation is not measured causal lift.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/output-schema) describes creative observations such as hook, offer, CTA, script and shots for authorized video material. Those observations can supply a separate contextual label table. They do not provide a competitor's private campaign CPA, attribution settings, conversion paths, or CRM results. Use only the advertiser's authorized performance exports to populate those fields and do not infer campaign credit from a public ad or assign one campaign's total conversions to every creative.

Static educational example only. No advertising account was accessed, bid or model changed, creative fetched, or Actor executed.
