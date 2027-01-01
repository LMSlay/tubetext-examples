# Reconcile Google Ads invalid-activity credits before comparing campaign CPA

A campaign can look more expensive in the ordinary performance report than in the billing-adjusted view. If costs are later credited for invalid activity, the ranking based on original CPA can differ from the ranking using credited spend.

Google's Invalid Activity Credit Report is documented for Search and Performance Max. It separates adjustments for previously invoiced activity from activity already screened out before billing. It also supplies adjusted performance metrics. A credit is not necessarily evidence that every affected click was deliberately fraudulent.

## Reconciliation checklist

1. Select the same account currency, campaign IDs, network and reporting period.
2. Verify whether the campaign type supports the Invalid Activity Credit Report.
3. Preserve the original report and retrieval time before comparing it with an updated export.
4. In the account's Report Editor, use the Search & PMax invalid-activity credit template where available.
5. Retain original clicks, interactions, impressions, cost and the same specified conversion action scope.
6. Keep invalid clicks already removed by real-time filters separate from later credited clicks.
7. Record the number of credited clicks/interactions and the associated amount in the credit report.
8. Calculate adjusted cost from original invoiced campaign cost minus that credit, or use the official adjusted cost already calculated. Never subtract the credit twice.
9. Calculate adjusted click count on the equivalent basis; never subtract clicks that were already removed from the original metrics.
10. Keep click and interaction denominators distinct, especially across formats.
11. Reconcile timing: the original activity can belong to an earlier month than the later invoice adjustment.
12. Compare conversion counts using the same maturity and attribution settings. Do not assume credited clicks automatically erase valid conversions.
13. Leave unavailable credited metrics unknown rather than zero. Confirm the invoice credit before claiming cash recovery; a billing adjustment is not necessarily a separate bank deposit.
14. Use campaign or supported network granularity only. Do not allocate credited amounts down to individual creatives without verified data.
15. Keep revenue, product costs, refunds and other operating expenses separate; adjusted CPA is not net profit.

## Synthetic check: two Search campaigns

Invented data, same date window and conversion definition. The conversion counts have been verified as unchanged in this example; all interactions happen to be clicks. Pre-billing filtered activity is already absent from the ordinary counts.

| Metric | Campaign A | Campaign B |
|---|---:|---:|
| Impressions | 2,000 | 2,000 |
| Original clicks | 100 | 75 |
| Original invoiced campaign cost | $100 | $90 |
| Valid conversion count in matched scope | 10 | 10 |
| Late credited clicks | 40 | 0 |
| Late credited amount | $20 | $0 |
| Original CPA | $10 | $9 |
| Adjusted clicks | 60 | 75 |
| Adjusted cost | $80 | $90 |
| Adjusted CPA | $8 | $9 |
| Original CPC | $1.00 | $1.20 |
| Adjusted CPC | $1.33 | $1.20 |
| Original CTR | 5% | 3.75% |
| Adjusted CTR | 3% | 3.75% |

Ten conversions on $100 spend initially made A look worse than B on CPA. After the credit A costs $8 per conversion rather than $10. Its adjusted CPC nevertheless rises because the credited clicks cost less on average than the clicks left in the denominator. That is a numerical result, not proof of improved creative.

If the $20 credit is posted in the next billing month, preserve both the invoice posting month and the original campaign cohort. Do not subtract it again from the $80 adjusted cost. Doing so would falsely report $60 spend and $6 CPA. If the credited amount or attribution scope is uncertain, the corrected rank remains unresolved.

## How public creative analysis fits

[TubeText's existing tools](https://apify.com/tubetext) can assist with analysis of supported public creative and user-authorized video: hooks, text, messaging and creative variants where available. They do not expose the advertiser's private Google Ads credit report, invoices, individual invalid clicks or settled conversion data. Combine an independently authorized campaign export with clearly labeled creative evidence; this is static teaching material, not a campaign change, live Actor run, or a guarantee that a credit will be issued.

## Official sources (checked 2027-01-01)

- [Google Ads Invalid Activity Credit Report](https://support.google.com/google-ads/answer/16826168)
- [About invalid traffic](https://support.google.com/google-ads/answer/11182074)
- [Invalid clicks definition](https://support.google.com/google-ads/answer/42995)
