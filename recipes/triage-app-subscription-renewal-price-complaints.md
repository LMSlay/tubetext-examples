# Triage app subscription renewal-price complaints without confusing an offer with a charge

A review saying that a subscription became more expensive is a signal for product and billing-support teams. It is not proof that the posted price applied to that subscriber, that the store collected it, or that the subscriber consented. Keep first purchase, trial eligibility, existing-price cohorts and later renewals separate.

## Why the distinction matters

- Duolingo's [Q3 2026 filing](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069692/duol-20260930.htm) reports subscription bookings of $278.368m versus $240.270m a year earlier (16% growth), and $269.985m recognized subscription revenue. Neither bookings nor revenue isolates the effect of changing renewal prices.
- A [December 21, 2026 iPhone user discussion](https://www.reddit.com/r/Appstore/comments/1ypyola/can_iphone_users_check_past_free_trials_across/) describes an advertised trial, a checkout disclosure of immediate billing and a reported A$99.99 charge. The user says support explained prior trial use; the refund outcome is not known. The review team should investigate offer eligibility and checkout wording, not automatically label the charge as a renewal-price increase.

## Rules to look up for the actual store and date

- [Apple renewal pricing](https://developer.apple.com/help/app-store-connect/manage-subscriptions/manage-pricing-for-auto-renewable-subscriptions/): developers can preserve existing subscription prices; notice and consent requirements vary; insufficient notice may postpone an increase. A required consent not provided can cause expiry.
- [Apple introductory offers](https://developer.apple.com/help/app-store-connect/reference/pricing-and-availability/in-app-purchase-and-subscriptions-pricing-and-availability/): eligibility is associated with a subscription group, not simply a monthly versus annual label.
- [Google Play base-plan price changes](https://developer.android.com/google/play/billing/price-changes): a new base-plan price normally places existing subscribers in a legacy-price cohort until migration. Changes to offer phases and subsequent base-price changes are distinct. Verify applicable notice requirements and opt-in/opt-out conditions.
- [Google Play subscription lifecycle](https://developer.android.com/google/play/billing/lifecycle/subscriptions): South Korean subscribers have additional consent requirements for some offer-phase price step-ups. Apple also documents [offer-conversion consent](https://developer.apple.com/help/app-store-connect/reference/in-app-purchases-and-subscriptions/consent-for-subscription-offer-conversions/). Do not generalize rules between territories or platforms.

## Start with a bounded public review sample

Use the [TubeText app review Actor](https://apify.com/tubetext/google-play-reviews-ai) for the documented Google Play workflow. Review the current [input](https://apify.com/tubetext/google-play-reviews-ai/input-schema), [output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) and pricing before running. The public README has contradictory statements about iOS coverage; this example does not rely on iOS retrieval. Authorized iOS review exports can be analyzed separately.

Record the app identifier, collection time, requested country/language and sampling limits separately from the review data. A requested locale is not the writer's billing country. Select successful review records, not app summaries, errors or aggregate insights. Preserve review text, date, rating, version and developer response when available; the public schema does not establish an individual order identifier or payment status. Leave missing fields unknown.

Use distinct labels:

- **Offer eligibility / initial charge**: the user expected a trial or discounted first period.
- **Scheduled renewal increase**: a current or projected renewal price changed.
- **Legacy cohort / retained price**: an existing subscriber reports a different price than the new offer.
- **Notice or consent**: the user reports a notice, missing notice, acceptance, rejection or lapse.
- **Cancellation or refund**: the user reports an attempt or outcome; a refund promised is not a refund received.
- **Unclear**: plan, billing period, currency or event type is missing.

A report may have more than one label. Keep quoted amounts, units and currencies separate; never convert a monthly offer into an annual charge without changing the unit. Review timestamps are not transaction dates.

## Synthetic triage examples

These rows are invented to demonstrate the classification, not sampled from any app.

| ID | Reported or observed event | Classification | Evidence still needed |
|---|---|---|---|
| R1 | New annual plan shows USD 80; old annual subscriber reports renewal at USD 40 | Legacy price; reported renewal | Cohort, matched product and receipt |
| R2 | User expected trial; reports USD 80 charged immediately | Offer eligibility / initial charge | Offer terms at checkout, eligibility, paid receipt |
| R3 | User sees upcoming USD 40 to USD 80 renewal notice | Scheduled renewal increase | Effective date, consent requirement and subsequent transaction |
| R4 | User says subscription expired after rejecting an increase | Consent / lapse | Store event, end of entitlement; no paid higher-price renewal implied |
| R5 | User says USD 80 charge was refunded; support response only promises a refund | Refund requested or promised | Refund transaction or credited amount |
| R6 | User says price went from 5 to 10, no currency or billing period | Unclear price increase | Plan, country, duration, currency and transaction type |

Here, none of the six examples establishes an independently verified charge. R1 does not prove the developer undercharged; R3 does not prove a renewal at the higher price; R5 cannot be reported as recovered funds.

## Reconcile only with authorized records

If investigating your own app, join aggregate review themes with permitted billing evidence: subscription product/base plan or group, offer eligibility, original disclosed price, renewal cohort, region and currency, actual renewal transaction and its date, applicable notice/consent state, and confirmed cancellation/refund records. Join only with a legitimate basis and do not publish private customer identifiers, receipts or purchase tokens.

Report counts over the bounded review sample, alongside matched billing-cohort counts from authorized records where available. Do not estimate churn, net revenue, refund incidence, charge correctness, or legal compliance merely from review counts. The useful deliverable is an auditable exception queue for support and product teams.

This is a static workflow, not a verified live Actor run, billing integration or automated compliance audit. No paid run or private account data was used.
