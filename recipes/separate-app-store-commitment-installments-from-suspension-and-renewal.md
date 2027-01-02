# Separate App Store commitment installments from suspension and renewal

When an app offers monthly billing with a 12-month commitment, a customer can turn off the next renewal while still owing installments under the current commitment. A failed monthly payment has a distinct recovery state. Do not count every cancellation or failed installment as a completed churn event.

## Identify the correct billing plan

Apple's [subscription availability help](https://developer.apple.com/help/app-store-connect/manage-subscriptions/set-availability-for-an-auto-renewable-subscription/) distinguishes annual subscriptions billed up front from annual commitments paid monthly. The latter option is currently not available in the US or Singapore, excludes watchOS and requires applicable OS and app SDK versions. Confirm the storefront and plan rather than inferring the plan from the displayed monthly price.

For monthly subscriptions with a 12-month commitment, turning off renewal prevents the next commitment from renewing, not the remaining installments in the current term. Apple describes the separate suspended state for unsuccessful monthly payments: access is interrupted, and Apple can attempt recovery for 90 days before recording churn if the payment is not recovered. Ordinary subscription billing grace periods do not apply to this plan. Other subscription types have different billing and recovery rules.

Sources: [Apple subscription commitment lifecycle](https://developer.apple.com/documentation/storekit/managing-lifecycle-of-monthly-subscriptions-with-a-12-month-commitment-), [Billing Grace Period](https://developer.apple.com/help/app-store-connect/manage-subscriptions/enable-billing-grace-period-for-auto-renewable-subscriptions/), [Analytics subscription metrics](https://developer.apple.com/help/app-store-connect-analytics/monetization/subscriptions/).

## Invented cohort, installment 3

Assume 100 distinct commitments in one applicable storefront reach their third installment at the same time. Ignore refunds, upgrades, new starts, and further billing events for this simplified observation.

| Observation | Count |
|---|---:|
| Commitments due at installment 3 | 100 |
| Paid successfully at due date | 88 |
| Entered suspension | 12 |
| Recovered by the end of the allowed window | 7 |
| Still suspended at end of day 30 (assume five of the seven recoveries have occurred by then) | 7 |
| Of original failures, not recovered at end of the full window and churned | 5 |
| Separately, members who turned off the next annual renewal | 20 |

Initial billing failure incidence is 12/100 = 12%. By day 30, there are five recoveries and seven unresolved suspensions; the latter are not seven confirmed churn events. At the end of the full window, 7/12 = 58.33% of the initial failures have recovered and five have churned due to that billing issue, or 5% of the original cohort. These figures do not measure overall voluntary churn.

The twenty renewal-off actions can overlap the other rows. Do not add twenty to five and report twenty-five users as having lost access. To measure future renewal or total churn, follow the actual state and event data through the commitment's end. Also, a recovery event alone does not establish how much money was collected; reconcile the relevant transactions, refunds and financial reports.

If every on-time payment in this scenario was €10, the on-time customer sales would be €880, not €1,000 of collected money. Later recoveries, fees, taxes and actual developer settlement remain separate.

## Make an accurate review scorecard

1. Use the authorized App Store Connect report scope for the app and commitment product. Filter for annual subscription duration and monthly billing frequency, then group by installment (period 1–12).
2. Track the commitment payment metric as events, and the suspended metric as a state. Reconcile transitions over time before adding them; avoid mixing overlapping reports.
3. Keep recovery, confirmed involuntary churn, renewal preference, and actual annual expiration separate.
4. Match public review samples by storefront, observation time, language and app version where possible. A complaint that "cancel didn't stop charges" or "access disappeared" is a symptom to investigate, not evidence of a specific transaction or legal conclusion.
5. Do not infer a reviewer's private subscription plan, payment status, personal identity, or whether a refund was due. Keep private billing records in the owner's authorized workspace.
6. Treat posted financial reports and settlements as separate from public review counts or estimated sales.

TubeText's [public review tools](https://apify.com/tubetext) can help prepare review-theme observations for supported platforms. Check each Actor's current supported sources before use. They do not provide private App Store Connect subscription states, payment attribution, account access, or settlement verification.

This is a static illustrative cohort. No App Store account, customer data, purchase, app configuration or Actor was accessed or tested.
