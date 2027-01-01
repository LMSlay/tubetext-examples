# Separate Google Play voluntary cancellations from subscription expirations

Negative reviews about a price or billing change can help a developer investigate churn. They do not reveal when subscriptions actually expired, how many declined renewals later recovered, or whether customers simply changed plans.

## There are different event clocks

[Google's subscription performance documentation](https://support.google.com/googleplay/android-developer/answer/7391949?hl=en) describes the Churn breakdown chart. The expirations view measures subscription exits; the cancellation-event view focuses on deliberate cancellations rather than system-driven expiry. The chart normally excludes plan movements, prepaid expirations and free trials; record the actual filter settings because changing these creates a different population. Grouping by reason distinguishes voluntary, involuntary and integration-related exits, among other categories.

[Google's subscription guide](https://support.google.com/googleplay/android-developer/answer/12154973?hl=en) explains that a failed renewal can pass through a grace period and account hold before expiration. Entitlement remains available during grace but not during hold. A user who turns off auto-renewal may still have already-paid access until the current billing cycle ends and can restore the subscription before that time. Do not treat a review saying “I canceled” as an expiration record.

## A fictional fixed cohort

Assume 1,000 initially paid, auto-renewing subscriptions; each row below represents a distinct subscription within this cohort. There are no new subscriptions; events are counted once per subscription for this exercise. Nothing here represents a live report.

| Initial event during month | Count | Outcomes by cutoff |
| --- | ---: | --- |
| User voluntarily cancels | 60 | 30 expired, 25 still within paid period, 5 restored |
| Renewal payment fails | 40 | 10 expired, 15 recovered, 15 still awaiting resolution in grace or hold |
| Subscriber changes plan | 20 | 20 continue on another plan |
| None of these events | 880 | 880 continue |

Voluntary cancellation events are 60, or 6% of this starting cohort. Realized expirations excluding plan changes are 40 (30 voluntary plus 10 involuntary), or 4%. The split is 75% voluntary and 25% involuntary among expirations. Payment recovery observed so far is 15/40 = 37.5%; another 37.5% remain unresolved. This is not a final recovery or permanent churn estimate.

If the analyst includes the 20 plan changes as a separate category in an analogous chart, the displayed event total grows to 60 and voluntary expirations become 50% of that total. This is not evidence that 60 subscribers left. Under the simplified cohort assumptions, 960 subscriptions have not finally expired; some are temporarily without entitlement and cannot be called active paying subscriptions.

Similarly, a simplistic $10 monthly-revenue exposure scenario gives $400 for the 40 expired subscriptions versus $600 if the analyst incorrectly counted all 60 cancellation events as final loss. These amounts are hypothetical future billing exposure, not the actual month's bank receipts or accounting revenue. The remaining open outcomes and plan pricing can alter future revenue.

## Connect review themes to the right evidence

Suppose 12 public reviews mention payment errors following an update, while 8 mention the price. Keep these as separate review-theme counts (one review can contain both). Compare with the authorized developer's subscription reason, tenure, platform/country, applicable cohort and time window, without equating them to actual canceled accounts. Do not attribute the ten expiry events to these reviewers. Verify specific backend or customer-support events where authorized, and track whether the unresolved retry cohorts have matured. Keep voluntary decisions, billing failures, unconfirmed price increases, plan switches and subscription expiration separate.

[TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) can help organize supported public review text and metadata. It does not read private Play Console financial reports, subscriber payment states, renewal retries or actual cash results. An account owner must provide authorized aggregate data separately. This guide is a static cohort exercise with 16 arithmetic checks; no actual Actor, review collection, billing report or subscription action was performed.
