# Separate Google Ads conversion restatement from retraction

A campaign's previously recorded purchase or lead values may change after a cancellation or partial return. A reviewer comparing two creative cohorts should reconcile these changes before treating an attractive original CPA or ROAS as the result.

## Two different changes

Google Ads [conversion adjustment guidance](https://support.google.com/google-ads/answer/7686447) distinguishes restating the value of a conversion while retaining its count, and retracting a conversion so it no longer contributes to count or value. A zero-value restatement or retraction is terminal for subsequent adjustments to the same conversion according to the current guidance. Earlier adjustments are processed ahead of later ones according to their adjustment time. A partial refund's restated value represents the revised total, not merely the refund amount.

This is distinct from increasing conversion values for a bidding rule or assigning an extra value to new customers. Use the actual authorized order, refund and conversion records. Do not change conversion identifiers or resubmit events merely to increase the reported count.

## Invented cohort comparison

Assume aligned conversion definition, attribution, currency and mature date window, no lifecycle premium or other value rule, and three distinct attributable purchases in each cohort. Each campaign spent $100.

| Cohort | Original purchases | Original value | Subsequent changes | Remaining count | Adjusted value |
|---|---:|---:|---|---:|---:|
| A | 3 | $300 | One $100 order refunded $40 (new value $60); one $100 order canceled | 2 | $160 |
| B | 3 | $240 | No adjustments | 3 | $240 |

A initially reports 3.0× conversion value/spend, B 2.4×. After the adjustments A reports 1.6× while B remains 2.4×. A's adjusted CPA is $50; B's is approximately $33.33. A restatement alone preserves the conversion count: correcting the $100 order's value to $60 reduces the total by $40, not $60. The cancellation accounts for the other $100 reduction and one fewer conversion.

If the remaining value of the partial-return order is later reduced from $60 to $30, the second adjustment is another $30 decrease, not a second purchase and not another $70 decrease. Preserve adjustment time and the last confirmed value. The example assumes successfully reported adjustments; do not mark a refund as reflected merely because it was exported or an upload was attempted.

## Reconcile reports with their scope

- In an authorized Ads report, inspect the conversion-adjustment breakdown (original and changed values/counts). The days-to-conversion-or-adjustment view uses time from the original impression for separate rows, not just the interval between purchase and refund. Google's [reporting guidance](https://support.google.com/google-ads/answer/7686449) recommends ending the report at least 30 days ago, longer for longer conversion windows. This does not guarantee future refunds are complete.
- Keep the conversion action and stable source transaction reference alongside the change time and confirmed upload/report outcome. Review eligibility and open disputes in the original system; a missing conversion is not automatically zero value.
- Use settlement data, fees, COGS, fulfillment, payment processing and refund costs for the actual profit calculation. Even a reconciled ad-attribution value is not a bank receipt or proof of causal creative performance.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) analyzes supported video creative content such as the message, hook and script. It can help describe creative groups but cannot retrieve private transaction adjustments, Ads reporting, attribution, conversion counts or net profit. Use your own authorized private records separately. This is fictional arithmetic, not a live campaign, an Actor execution or an adjustment upload.

Sources checked 2026-12-30: [About conversion adjustments](https://support.google.com/google-ads/answer/7686447); [conversion adjustment report interpretation](https://support.google.com/google-ads/answer/7686449).
