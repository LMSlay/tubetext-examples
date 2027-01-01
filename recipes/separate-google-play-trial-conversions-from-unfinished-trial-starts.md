# Separate Google Play trial conversions from unfinished trial starts

A trial offer may look worse if many users are still in their free trial, or look better if only the early converters have finished. Compare the same trial-start cohort and eventual outcome before interpreting changes in monetization or public billing complaints.

[Google Play's subscription performance help](https://support.google.com/googleplay/android-developer/answer/7391949?hl=en) explains that trial conversion and cancellation rates use completed offers as their denominator: those for which the offer has ended through cancellation or conversion. It also describes separate subscription, base-plan and offer views; switches may appear differently at each level. Active subscriptions may include free trials. Do not use that count as a paid-subscriber count.

## Synthetic cohort comparison

Assume each trial start below represents one distinct trial offer in a fixed, known start cohort. The ledger is complete as of a single observation date; any unresolved start is still active or has not reached a terminal trial outcome. No offer switches, duplicates, refunds or billing retries are included.

| Trial-start cohort | A (newer) | B (mature) |
| --- | ---: | ---: |
| Starts | 100 | 100 |
| Converted to paid | 48 | 70 |
| Canceled before paid conversion | 12 | 30 |
| Unresolved | 40 | 0 |
| Completed outcomes | 60 | 100 |
| Paid / completed | 80% | 70% |
| Canceled / completed | 20% | 30% |
| Paid so far / all starts | 48% | 70% |

A's completed-offer conversion rate is higher, but it is based on a partially matured group. The 48% start-cohort share is an observed-to-date proportion, not A's final paid conversion rate. Counting the 40 unresolved offers as cancellations would produce a false 52% cancellation share.

If there are exactly two possible final outcomes and no starts are later added or removed, A's eventual paid count could be anywhere between 48 and 88. The corresponding final start-cohort rate would be 48%–88%, which includes values both below and above B's 70%. If 24 of those 40 unresolved offers eventually convert and 16 cancel, A finishes at 72 paid and 28 canceled, or 72% conversion. This is an illustration, not a prediction. Compare at the same maturity if the offer lengths or observation dates differ.

Conversion is not collected revenue or profit. To compare economics, use authorized actual payment/proceeds, refunds, trial-serving cost, billing and support costs for the relevant cohort. Pending payment or continuing access is not proof of successful collection.

## Compare billing complaints against your own outcomes

[Google Play's subscription policy](https://support.google.com/googleplay/android-developer/answer/9900533?hl=en) requires clear information about trial-to-paid transition, price and cancellation. Public review themes can help identify unclear offer terms, renewal timing or access issues, but they do not independently establish the actual trial state, cancellation date or payment receipt.

[TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) provides a public review collection workflow for specified apps. For an authorized export, match package ID, language, store scope, date window and observed version when available. Count only the eligible review rows, keep sample caps and missing fields visible, and link themes to repeatable evidence. See the [public review CSV workflow](google-play-competitor-reviews-csv.md). Public reviews cannot retrieve private trial-conversion telemetry or prove that an individual's payment dispute was resolved.

Use separate tables for completed trial outcomes, unresolved starts, billing metrics and public review themes. If no trial outcome completed in a known cohort, paid/completed is undefined; if the outcome dataset is unavailable, it is unknown. Do not relabel missing data or pending trials as cancellation.

This is a static education example using invented counts. No subscription, Play Console, private financial record or live Actor was accessed or tested.
