# Reconcile shared comment-report costs by billing account

A report used by several teams can be valuable without creating several paying customers or several separate charges. Conversely, a paid run can generate no accepted report. Track both consumption and spend.

A real illustration of the distinction: in [an official 2025 disclosure](https://www.gov.uk/government/publications/vmd-foieir-requests-june-2025/foi-social-media-management-and-social-listening-tool), the UK Veterinary Medicines Directorate reported using Brandwatch through its parent department's contract rather than paying separately. This is a separate service and organization, not a TubeText customer.

## Three records, three keys

For research that you are authorized to conduct, [TubeText's YouTube & TikTok Comments API](https://apify.com/tubetext/youtube-tiktok-comments-api) documents per-video analysis such as themes, sentiment, observed comment counts and a coverage note, as well as optional raw rows. The inputs are video URLs, not an unrestricted social-listening firehose.

Make three small tables in your own workspace:

- **Report:** report ID, source URL, retrieval window and timestamp, requested scope/cap, observed coverage, taxonomy version, acceptance and run ID.
- **Usage:** report ID, internal team ID, accepted delivery or observed reuse, date. Deduplicate repeated records. A delivery is not proof that a reader understood or acted on it.
- **Spend:** billing-account ID, unique ledger entry, associated run (if known), currency, posted amount and period. Reconcile available records from the authorized billing account; don't infer charges from a dataset row count.

These are proposed internal columns, not Actor output or user-tracking features. Use team aliases and aggregated usage; avoid collecting identifiable reader or commenter data.

## Worked example

Fictional USD amounts only. These are not actual Actor prices.

| Report | Run | Accepted? | Teams with confirmed receipt |
|---|---|---|---|
| R1 | J1 | Yes | Editorial, support, research |
| R2 | J2 | Yes | Support |
| R3 | J3 | No | None |

| Billing account | Ledger entry | Run | Posted cost |
|---|---|---|---:|
| A | E1 | J1 | $1.20 |
| A | E2 | J2 | $0.90 |
| A | E3 | J3 | $0.30 |

Two accepted reports, four distinct report-team deliveries, three recipient teams and one billing account. The recorded cost for the batch is $2.40, including the unsuccessful run. Cost per accepted report is $1.20; multiplying cost by recipient count would be wrong. Four deliveries are not four paying organizations. A duplicated E1 export row does not add another $1.20.

If another account's usage or charge is unknown, leave it unknown, not zero. Where a report is reused, confirm scope, time window, access permission and unchanged source revision before relying on it. A report based on a bounded ranked sample is not the entire audience or a measure of purchases.

## Next decision

For a repeating workflow, compare accepted reports and their cost over comparable periods, including retries and other applicable expenses. Record whether a team actually requests another report; a renewal or additional payment requires separate billing evidence.

The [current Actor pricing page](https://apify.com/tubetext/youtube-tiktok-comments-api/pricing) distinguishes analysis, additional comments, raw comments, an AI processing event when usable results are absent, and Actor Start. Do not assume every failure or every free-plan run costs nothing. Use actual posted amounts and account terms.

This static example is a reconciliation method, not a live run, usage tracker, revenue claim or guarantee of savings.
