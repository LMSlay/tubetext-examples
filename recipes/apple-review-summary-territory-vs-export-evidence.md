# Verify a claim from an App Store review summary against the right storefront

A storefront's review summary is a useful reading aid, not a count of reports. A theme can appear in one territory's summary and not another without establishing that users in the second place never reported it.

[Apple's App Store Connect API](https://developer.apple.com/documentation/appstoreconnectapi/customer-reviews) distinguishes individual reviews from AI-generated summaries for a specific territory. [Apple's App Store Connect walkthrough](https://developer.apple.com/videos/play/wwdc2025/328/) also describes showing when a summary was last generated. A currently visible summary and reviews exported today are not necessarily from the same snapshot.

## Fictional example: a sign-in complaint

| Evidence | What it supports |
| --- | --- |
| US summary mentions sign-in | A theme worth checking in the US reviews |
| GB summary does not mention sign-in | No finding about the number of GB sign-in complaints |
| Same-day exports of 50 reviews per territory find 4 US and 1 GB signed-out errors | 4 of 50 and 1 of 50 **sampled reviews** after checking context, not affected users or market-wide rates |

Record app ID, storefront, collection time, review sort and cap, and summary generation time if available. Separate a matching complaint from an unrelated mention, retain review identifiers or links when present, and compare matched windows before making release claims. If a summary isn't available, mark it unavailable rather than treating that as zero complaints. Never infer sample size from summary wording.

[TubeText App Reviews](https://apify.com/tubetext/google-play-reviews-ai/input-schema) documents country-specific public review rows and optional analysis. Its own AI report is not Apple's storefront summary or a complete owner export. TubeText Labs maintains the Actor. This comparison is fictional; no app, account or Actor was queried for the numbers.
