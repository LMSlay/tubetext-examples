# Triage mobile purchase-restore complaints without losing user data

A customer who says "I paid but premium is locked" may have several different problems. A subscription in good standing, a purchase linked to the correct account and product, the app's entitlement, a working feature, and intact local data are separate observations. Closing a support case merely because a restore screen returned success can miss a real regression.

## Why separate the observations?

In a [December 22, 2026 Podcast Addict discussion](https://www.reddit.com/r/PodcastAddict/comments/1yr9gvz/premiumadfree_refuses_to_work_ive_tried_everything/), a customer reported seeing an active subscription while the paid features remained unavailable. They subsequently reported that premium appeared to work after starting without their backup, but their history, statistics and settings had been lost. The app's team pointed to the Google Play account used at installation; the actual cause and recovery of the lost data were not independently established.

The app's [purchase FAQ](https://podcastaddict.com/faq/10) distinguishes older one-time purchases from newer entitlements and describes account verification. Its [support FAQ](https://podcastaddict.com/faq/610) advises preserving diagnostic information before uninstalling or clearing app data. Its [backup FAQ](https://podcastaddict.com/faq/20) explains that a restore replaces the local baseline and that downloaded audio files are outside the backup. These are product-specific instructions, not a prescription to erase data.

## A review-to-support evidence checklist

| Field | Evidence to record |
|---|---|
| Public source | Store, app identifier, review date, app version if available, original symptom; mark missing values |
| Payment | Unverified from public text; in a private authorized support workflow use the store's verified purchase state |
| Account and product match | Use authorized account and product mapping; do not match public reviewer names to billing records |
| Entitlement | Distinguish unknown, pending, absent, and active verified grant |
| Actual feature | Record a targeted retest, with version and environment, rather than assuming a grant unlocks it |
| Data preservation | Backup verified? Library/history/settings intact? Downloads separately checked? |
| Resolution | User-confirmed feature and data retest, partial recovery, or unresolved; refund requests and settled refunds are separate |

For Android, the [Google Play Billing integration guide](https://developer.android.com/google/play/billing/integrate) distinguishes pending payment, verified purchase and entitlement delivery and discusses discovering purchases when the app resumes. For iOS, [Apple's restore guidance](https://support.apple.com/en-us/108096) distinguishes restorable purchases and account identity; [StoreKit restore testing](https://developer.apple.com/documentation/storekit/testing-restoring-purchases-in-xcode) includes an empty-entitlement test. A restore request alone does not guarantee a purchase exists.

## Synthetic triage examples (not real transactions)

The cases below are invented. They illustrate what an app owner's authorized QA team might conclude, not what review analytics can verify.

| Case | Verified purchase/account | Grant | Feature retest | Data retest | Outcome |
|---|---|---|---|---|---|
| A | pending | absent | locked | intact | payment pending |
| B | purchased, mapping unknown | unknown | locked | unknown | mapping review required |
| C | purchased, matched | active | locked | intact | feature regression investigation |
| D | no qualifying purchase in checked test account | absent | restore result empty | intact | no matching purchase in test context |
| E | purchased, matched | active | working | history lost | partial recovery, data regression |
| F | purchased, matched | active | working | intact | verified end-to-end recovery |
| G | review reports paying; no private evidence | unknown | reported locked | unknown | review signal only |

Do not ask customers to repurchase, erase local data, or publish receipts or account identifiers based on these labels. Preserve diagnostics and check a current, restorable backup before any destructive troubleshooting. If account identity, entitlement or billing details are necessary, route the issue to the app's authorized private support team. Follow the actual provider's instructions for product-specific restore behavior.

## Use public Play reviews as the discovery layer

[TubeText Google Play Reviews + AI Insights](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents review text, date, rating, appId, appVersion, helpful votes and developer reply fields, as well as optional summary and error information. Filter to review records with successful status, retain the app and collection scope, and group public symptoms such as "premium locked", "restore empty", or "history missing after recovery". Keep a developer's reply separate from a user-confirmed retest. Use a local incident key if needed; do not treat it as a store order ID.

The exported sample can help prioritize an investigation or regression test. It cannot identify a private customer, check a transaction, grant access, confirm a refund, or measure the incidence among all purchasers. Those require separate authorized records and consent where applicable. No live Actor run, private account inspection, billing test or support integration was performed for this example.
