# Triage app review billing claims without counting confirmed charges

A review can be a high-priority billing complaint even when the developer cannot establish that the reported transaction was made by their app. Treat it as a customer report, not proof of a charge or proof that the reviewer is wrong.

## Keep the public report and billing evidence separate

From permitted review records, preserve the app identifier, store, observation time, review date, reported problem and any amount or cadence explicitly mentioned. The [TubeText app reviews output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) describes review text, dates, ratings and other review metadata. It does not establish individual purchase history, bank transactions, entitlement state, or refund status. A star rating is not a count of billing incidents.

For your own app, authorized staff can compare the report with the correct app package, purchase route, product catalog and offer configuration at the alleged time. [Google Play Billing](https://developer.android.com/google/play/billing) distinguishes purchases of individual products from subscriptions. Current product configuration alone does not establish the historical transaction. Multiple purchase events, pending payments and refunds may need independent verification.

Handle transaction records only in the authorized support/billing system. Do not ask a reviewer to post receipts, payment details, identifiers or other personal data publicly.

## Example triage table

Fictional scenarios, not actual customer reviews or payment records.

| Report | Authorized evidence | Triage outcome |
| --- | --- | --- |
| A claims $8.49 monthly | Current catalog has a single-purchase option; historic billing data unknown | Inconsistent with current catalog; investigate |
| B claims double payment | Two confirmed charges for the same intended entitlement in the authorized system | Verified billing issue for B; use support process |
| C claims a subscription renewed | A matching subscription renewal is independently confirmed | Verified renewal; investigate the reported issue, not automatically a wrongful charge |
| D claims a charge with no amount | No supporting information yet | Unverified billing complaint; request contact through appropriate private support |
| E says the app is expensive | No allegation of a transaction problem | Pricing feedback, not a billing-incident report |

The sample contains four transaction-related reports, two observations with independently confirmed transactions, and one verified duplicate-charge scenario. Do not use any of those counts as the app-wide payment-incident rate. Multiple reviews can describe the same event; a transaction-level denominator requires separately authorized transaction data.

A negative review or an apparent inconsistency is not proof of a policy violation. Google's [review reporting help](https://support.google.com/googleplay/android-developer/answer/7318385) describes the platform's review process, and the [ratings and reviews policy](https://support.google.com/googleplay/android-developer/answer/9898684) prohibits manipulation. Keep public replies focused on the issue and direct sensitive details to private support. Never offer an incentive to change a rating or assume the platform will remove an unfavorable review.

This is a static support-triage example, not a product test, payment verification, review removal service or guarantee of a report outcome. No billing records, reviews, Actor runs or platform actions were accessed for the sample.
