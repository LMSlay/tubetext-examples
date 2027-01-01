# Separate App Store purchase counts from unique paying users

A release can attract a burst of repeat purchases while the number of customers who pay barely changes. Summing the paying-user column of an App Store Purchases CSV can also inflate the apparent customer count. Keep the store's approved revenue reports separate from public review observations.

## Before preparing the release scorecard

1. Identify the app by its Apple identifier, not its localized name.
2. Record the report type, date range and granularity (daily, weekly or monthly).
3. Use one consistent report scope; do not append overlapping daily and monthly exports as if they were separate sales.
4. Keep the source files and report instance times; account for late deliveries and corrections before final comparison.
5. Keep purchase counts distinct from payer counts.
6. Do not add the Paying Users field across SKU, source, device or date rows; the same account can appear more than once.
7. Obtain the unique payer metric for the intended whole period from authorized App Store Connect analytics, rather than trying to reconstruct individuals from anonymous aggregate rows.
8. If that total is unavailable, report unknown; never infer identities or join reviewers to purchases.
9. A paid renewal is not necessarily a new paying customer. Use a dedicated acquisition or conversion cohort where available.
10. Record refunds separately, including partial refunds that reduce money without decrementing purchase counts.
11. Keep customer sales and estimated developer proceeds in separate fields.
12. Reconcile estimated proceeds to the applicable financial report and actual settlement; do not call estimates bank receipts or net profit.
13. Compare review themes using the same public sampling window, store, language and version when available; count only observed reviews.
14. Do not divide public review counts by payers and label the result a customer complaint rate: the populations are not linked.
15. Keep tax, payment timing and operating costs separate from the store estimates.

## Worked example (entirely fictional)

Assume one app, one month, USD, positive purchases grouped into independent SKU rows. These artificial account labels explain the overlap; they are **not present in** an Apple aggregate report.

| SKU | Illustrative paying accounts | Paying Users in row | Purchases | Sales | Estimated proceeds |
|---|---|---:|---:|---:|---:|
| A | A1, A2, A3 | 3 | 5 | $50 | $35 |
| B | A2, A3, A4 | 3 | 4 | $40 | $28 |

There are nine purchases and \$90 of sales, but four distinct paying accounts, not six. Estimated proceeds are \$63 before a separate hypothetical partial refund of \$5 in sales and \$3.50 in proceeds. The partial refund row has zero purchase-count change. Under those assumptions:

| Check | Expected |
|---|---:|
| Sum of positive purchase counts | 9 |
| Invalid sum of row payer counts | 6 |
| Actual unique payers in the fictional cohort | 4 |
| Relative overstatement from summing | 50% |
| Sales after the illustrative refund | $85 |
| Estimated proceeds after the illustrative refund | $59.50 |
| Correct proceeds per unique payer | $14.875 |
| Incorrect proceeds divided by row payer sum | $9.9167 |
| New payers from these rows alone | Unknown |
| Bank settlement and net profit | Unknown |

Without the illustrative account membership, even the overlap of the two payer counts is unknown. For these two positive rows only, the possible union is between three and six accounts. Do not substitute either bound for the actual metric. Real report suppression or differing scope can invalidate even that simple bound.

## Where public review analysis fits

If the product team already has a review export or a lawful public review sample, group actual comments into concrete themes (e.g. login, onboarding and price confusion), preserve examples for human review and compare like-for-like release windows. TubeText's public review tools are for review data, not the owner's private transactions, App Store Connect reports, cross-SKU payer identity or payment reconciliation. Check current supported platforms and input/output fields before selecting an Actor from [TubeText](https://apify.com/tubetext). This is a static analytical example; no Actor or proprietary account was run.

## Official references (checked 2027-01-01)

- [App Store Purchases report fields and row-level paying-user aggregation](https://developer.apple.com/documentation/analytics-reports/app-store-purchase)
- [App Store Connect metric definitions](https://developer.apple.com/help/app-store-connect-analytics/reference/metrics-definitions/)
- [Sales analytics and download-to-paid cohorts](https://developer.apple.com/help/app-store-connect-analytics/monetization/sales/)
