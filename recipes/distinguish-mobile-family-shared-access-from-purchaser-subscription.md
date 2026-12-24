# Distinguish mobile family-shared access from a purchaser subscription

A review that says a paid feature disappeared on a spouse's or child's device does not establish that a paid subscription was cancelled, that a refund was issued, or that the same access was purchased twice. For product teams, family-sharing complaints are a distinct QA category.

## Evidence before classification

Apple's [Family Sharing implementation guide](https://developer.apple.com/documentation/storekit/supporting-family-sharing-in-your-app) explains that shared access can generate a distinct receipt and transaction for each family member. The [transaction ownership field](https://developer.apple.com/documentation/storekit/transaction/ownershiptype-swift.property) distinguishes direct from shared access. Sharing is configured per eligible product, not inferred from an app being downloadable by a family. See [App Store Connect's product setting](https://developer.apple.com/help/app-store-connect/configure-in-app-purchase-settings/turn-on-family-sharing-for-in-app-purchases) and [Apple's subscription sharing guidance](https://support.apple.com/en-us/108107).

Three separate questions:

1. Does this exact product or subscription tier support sharing, and have the relevant settings been enabled?
2. Does the affected app account have a verified current entitlement, and is there a separate active direct purchase?
3. Was a payment actually captured, renewed, or refunded? A beneficiary transaction is not itself a second purchase.

[App Store Server Notifications](https://developer.apple.com/documentation/appstoreservernotifications/notificationtype) distinguish revocation events; a family member may lose shared access when sharing stops or the purchaser receives a refund. The [current-entitlements documentation](https://developer.apple.com/documentation/storekit/transaction/currententitlements) describes verification against current access. A revoked shared entitlement does not establish that every entitlement for that account is revoked. [RevenueCat's family-sharing guide](https://www.revenuecat.com/docs/platform-resources/apple-platform-resources/apple-family-sharing) also distinguishes its shared-access events from revenue charts and notes limitations on linking a beneficiary to the original purchaser.

## Review triage, not receipt verification

For cross-platform products, use authorized customer feedback or sampled public Android reviews to find symptoms such as “restore finds nothing,” “family plan not recognized,” “subscription missing on Android,” or “prompted to purchase again.” [TubeText's Android public review collection](https://apify.com/tubetext/google-play-reviews-ai) documents rating, text, date, app version and available developer responses. Its current listing contains conflicting descriptions of iOS collection; this example does not rely on or claim verified iOS retrieval. For your own iOS app, Apple provides the authorized [App Store Connect customer-review API](https://developer.apple.com/documentation/appstoreconnectapi/get-v1-apps-_id_-customerreviews).

Keep store, app ID, territory, version if present, reported tier, device platform and complaint evidence separate. Product and account scope matter: an app-level cross-platform group plan is not automatically Apple's Family Sharing for an existing purchase. Review text can identify a claimed symptom, not the transaction owner or status.

## Synthetic QA matrix

These are invented records and expected triage outcomes, not a live app, purchase, StoreKit run or Actor test. Each row assumes a fresh verified entitlement state except the expressly unknown rows.

| Situation | Direct access valid? | Shared access valid? | Expected classification |
|---|---|---|---|
| Owner's current direct purchase | yes | no | direct entitlement |
| Eligible spouse's current shared access | no | yes | shared entitlement |
| Sharing revoked but independent direct entitlement remains | yes | no | direct entitlement remains |
| Sharing revoked, no other access | no | no | neither verified |
| Owner refunded, no other access | no | no | neither verified |
| Only old receipt or review available | unknown | unknown | verify current state |
| Old and new product IDs or account mapping unresolved | unknown | unknown | verify product/account; no payment assumption |
| Replay of an already processed shared event | no | yes | shared entitlement; do not count replay again |

One synthetic log has four events: one direct purchased transaction, two different family-shared beneficiary transactions and one replay of a beneficiary event. After deduplicating on the verified provider transaction identity within its scope, there are three transactions, only one classified as directly purchased. Even that count is not a unique payer or net-revenue count in general: a purchaser can renew or buy multiple products, and refunds/fees require separate settlement records.

## Turn signals into release checks

- Rank complaint themes separately from billing metrics; do not calculate churn or refunds from reviews.
- Use only authorized, minimized diagnostic records, and do not ask customers to expose payment details or unrelated family identities in public reviews.
- For a claimed sharing failure, compare exact product eligibility, settings, verified current entitlement, account mapping and current app version. For a reported buy-again prompt, separately verify whether another purchase actually occurred.
- Preserve any valid independent entitlement while resolving shared-access changes; use the official purchase/restore flow rather than asking a customer to repurchase or delete their data.
- Treat a support reply or a promised patch as a report until the affected path is verified. Do not infer the count of paying customers from shared beneficiaries, reviews, or restore calls.

This worksheet is a static review-triage method, not an entitlement or receipt-validation integration. No private transaction records or customer accounts were accessed.
