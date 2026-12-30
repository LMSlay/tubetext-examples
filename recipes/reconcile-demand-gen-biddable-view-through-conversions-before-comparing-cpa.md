# Reconcile Demand Gen biddable view-through conversions before comparing CPA

When the main conversion column increases after a change in bidding measurement, a spreadsheet may report lower cost per acquisition even if the number of verified purchases in the order system has not changed. This is especially important when video ads and images share a creative review.

## Confirm the reporting definition, not just the column label

Google's [Demand Gen VTC optimization help](https://support.google.com/google-ads/answer/16399666?hl=en) describes an option that includes eligible view-through conversions in the primary conversion count for bidding. The listed supported inventory includes YouTube, Display and Discover for video assets. The dedicated VTC column can still contain view-through conversions from both biddable and non-biddable actions. An impression-attributed conversion in the primary column is therefore not the same total as the dedicated VTC column.

The [general view-through conversion help](https://support.google.com/google-ads/answer/16542520?hl=en) also explains the distinction between view-through reporting and biddable conversions. It describes a different default and inventory scope from the dedicated Demand Gen page (which refers to newer campaigns and broader supported inventory). Do not rely on either default to infer the state of an actual campaign: check the saved campaign settings, action eligibility and reporting date in the owner's account.

Use the Ad event type breakdown for the primary conversion column. An eligible conversion is attributed to the highest ranking event in the documented hierarchy: click, engaged view, then impression. A video impression is not evidence of viewing an entire hook. The underlying settings and attribution windows determine which events are eligible.

## Example: report on a fixed fictional spend and conversion action

Suppose both alternative reports represent the same fictional $600 spend, purchase goal and event evidence. Only the inclusion setting differs. This is a bookkeeping illustration, not the outcome of enabling a bidding option on a real campaign.

| Report field | Optimization off | Optimization on |
| --- | ---: | ---: |
| Primary click-attributed purchases | 20 | 20 |
| Primary engaged-view-attributed purchases | 10 | 10 |
| Primary impression-attributed purchases included in Conversions | 0 | 15 |
| Main Conversions column | 30 | 45 |
| Dedicated VTC column (all actions / eligible and non-biddable) | 22 | 22 |
| Cost / main Conversions | $20.00 | $13.33 |
| Independently recorded order-system purchases | 28 | 28 |

With these made-up values, the reported main conversion count increases by 15 (50%) and the apparent CPA falls by one third. Click plus engaged-view credit is unchanged at 30, and the independently recorded purchase count is unchanged at 28. The VTC column is wider than the primary impression-attributed count: 22 versus 15. Adding 22 to 45 would double-count the 15 included credits and mix secondary/non-biddable actions. Adding 22 to 30 also mixes scopes. The difference of seven is not seven confirmed incremental purchases.

For this example, spend per independent order-system purchase is $600/28 = $21.43 in either report. It is a simple ratio, not ad-attributed CPA: the 28 orders can include other sources, and attribution windows and event deduplication still matter.

## What to preserve in a real review

Keep the same account, campaign/ad group, date basis, cost currency, conversion action definitions, and attribution windows in comparisons. Export the primary conversion breakdown by event type, the dedicated VTC column, enabled status of the VTC setting, and independent order/settlement totals where permitted. Label unknown or unreported values explicitly. Confirm whether the source is a video asset and whether the action is a supported directly tracked online action; the dedicated Google page documents limits including offline conversions and store visits.

Do not claim causal lift from a broader count. Google explicitly differentiates this bidding feature from measuring purchases that would not have occurred otherwise. A true causal comparison needs appropriate controlled evidence. Do not infer that the video hook is better merely because impression credit increased.

## Apply creative analysis separately

The [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents hook, offer, CTA, script and shot-level analysis for accessible ads or authorized supplied videos. Use the [input schema](https://apify.com/tubetext/video-ad-analyzer/input-schema) to scope a retained reference batch and link each analysis to the correct asset revision. The tool does not grant access to private bidding settings, attribution events, conversions, or order systems. Those must come from the owner's authorized exports. Color-code or flag a changed conversion definition before ranking the associated creatives.

This is a static example, not a Google Ads account change, live campaign test, Actor run, or claim of realized improvement.
