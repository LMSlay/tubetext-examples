# Separate Apple's retention message saves from paid subscription renewals

A retention message can change what happens on a cancellation screen without producing a successful subscription payment. For developers investigating public reviews about subscription prices or cancellations, it is important to distinguish the two.

Apple [announced the availability of retention messages on November 4, 2026](https://developer.apple.com/news?id=fk9ps3gv). In [App Store Connect subscription analytics](https://developer.apple.com/help/app-store-connect-analytics/monetization/subscriptions/), Save Rate is the complement of cancellations divided by cancellation-screen views. A save is a decision on that screen, such as opting to stay, select an offer, or change plans; Apple does not require a successful payment for this interaction metric. Those decisions may be followed by another cancellation attempt, billing failure, or a later successful renewal.

## Synthetic example, not real subscription data

Two illustrative configurations ran in separate cohorts. Cancellation-screen events shown below are not unique people. Each example has an independently known, hypothetical cohort of 80 distinct subscriptions that reached a comparable next renewal deadline. Assume the follow-up is complete for both; in real exports, comparable follow-up and linkage must be established separately.

| Observation | Message A | Message B |
|---|---:|---:|
| Cancellation screen views | 100 | 100 |
| Cancellation actions | 55 | 65 |
| Save events | 45 | 35 |
| Save rate | 45% | 35% |
| Distinct subscriptions in the independent renewal cohort | 80 | 80 |
| Paid successfully by the follow-up deadline | 18 | 25 |
| Paid-renewal rate for that cohort | 22.5% | 31.25% |

A looks better on screen saves by 10 percentage points. B looks better on paid renewal in the illustrative independent sample by 8.75 percentage points. No conclusion that B caused seven more payments follows from this non-random example. Do not treat the 45 saves as 45 unique subscribers or as $450 of revenue at a hypothetical $10 price. Subsequent refund, discount, store commission and taxes also affect receipts.

## Keep the report dimensions consistent around November 4

Apple's [Retention Messaging report](https://developer.apple.com/documentation/analytics-reports/app-store-retention-messaging.md) uses aggregate interaction counts, with daily data complete within four days and historical availability starting April 20, 2026 on request. It has no unique subscriber identifier. Starting November 4, 2026, the old "Text message with optional image" category was split into "Text message" and "Text message with image". Do not invent the pre-change image split or compare a single new subtype to the entire old category.

For example, if an old combined type had 120 views and 36 saves (30%), and a later sample has 80 text views/24 saves plus 40 image views/12 saves, combining the two later types gives 36/120 = 30%, not evidence of a change merely because the report now has two category rows. Keep no-message, offer and switch-plan categories separate. Even a stable pooled rate does not establish comparable exposure, offer eligibility or causal impact.

## Build an honest review and retention scorecard

- For authorized analytics, retain the observation dates, subscription plan and group, territory, device, message ID and category; allow for the report's completion window. Compare the saved and canceled event measures under the same filters, without silently treating unknown or incomplete rows as zero.
- Separately measure paid subscription retention, voluntary and involuntary churn, offer starts and later paid conversions at aligned maturity. Use account-authorized aggregate metrics or independently verified first-party cohorts; the retention report itself cannot be joined to individual review authors.
- Treat public comments about cancellation flow, billing or a confusing offer as qualitative evidence. They do not prove a retention message was displayed, that a payment succeeded, or that an individual reviewer remained subscribed.

[TubeText's public review tools](https://apify.com/tubetext) can organize review-theme evidence for their supported sources. Verify each Actor's documented platform coverage before using it. They do not read private App Store Connect analytics, subscriber identifiers, successful private renewals, proceeds or payment outcomes.

The numbers are fictional static checks. No Apple account, private report, Actor execution, payment, or app configuration was accessed.
