# Compare video ad CPA by conversion action, not All conversions

Two video creatives can switch places in a performance ranking when one is credited with many preliminary actions and the other with more purchases. The ad's hook or visual call to action cannot tell you how the account's conversion goals were configured.

## Keep the action and campaign goal explicit

[Google Ads' primary and secondary conversion action documentation](https://support.google.com/google-ads/answer/11461796?hl=en) distinguishes actions typically used for bidding and reported in the main conversion column from observational actions ordinarily visible in All conversions. The campaign must use the relevant goal; a custom goal can include a secondary action for reporting/bidding, so do not infer actual optimization from a label alone. Google's [All conversions explanation](https://support.google.com/google-ads/answer/3419678?hl=en) also explains that this larger column can include other measured events, including view-through conversions.

For each own authorized campaign export, record the campaign and creative/version identity, goal and action, counting rule, attribution setting, date/cohort basis, spend and whether the action is included in the reporting column. Keep separate purchase, lead, page-view and other action counts, rather than summing them as distinct people. Check tracking and any duplicate purchase event sources before comparing purchases.

## Synthetic example: equal spend, different event mix

Suppose both campaigns use comparable purchase measurement, and their only secondary action in the illustrative export is a landing-page event.

| Creative | Spend | Purchase events | Landing-page events | All conversion events | Cost / all events | Cost / purchase event |
|---|---:|---:|---:|---:|---:|---:|
| A | $120 | 6 | 24 | 30 | $4 | $20 |
| B | $120 | 8 | 7 | 15 | $8 | $15 |

A appears cheaper per combined event, while B has lower measured cost per purchase. These totals are neither unique customers nor proof of incremental purchases. If A and B use different purchase definitions, attribution models or windows, flag the comparison as unresolved rather than assigning a winner. If B's purchase count is missing, its purchase CPA is unknown; if zero, a finite CPA cannot be computed.

## Connect creative research to your own measurement

The [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents public competitor ad discovery and creative analysis, including observed hooks, offers, CTAs and other video features. The [output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) describes the available creative identifiers and analysis. Use this evidence to form test hypotheses or annotate your own authorized creative export with exact version identity. A competitor video opening with a purchase CTA does not reveal the competitor's configured conversion action, spend, purchase CPA or revenue. A public ad library observation is not an attribution report, and a calculated CPA is not profit.

Only join private performance data that you have authorization to use; do not request competitors' private account details. This is a synthetic calculation, not an actual campaign result, and no Actor was run. Consult [current collection pricing](https://apify.com/tubetext/video-ad-analyzer/pricing) before running creative analysis.
