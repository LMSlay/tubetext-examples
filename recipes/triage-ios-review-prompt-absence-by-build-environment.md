# Triage an iOS review prompt that appears in development but not in TestFlight

An app developer might call the StoreKit review request at the end of a task, see the system sheet in a local build, then observe no sheet in a TestFlight build. A public App Store review export cannot tell whether the request was displayed, dismissed or submitted.

## Different build environments, different evidence

[Apple's StoreKit RequestReviewAction documentation](https://developer.apple.com/documentation/storekit/requestreviewaction) describes conditional prompt presentation in a distributed production app. People can opt out. Apple limits prompt presentations; prior ratings, the app version and timing affect eligibility. In development, a request can deliberately display the system view for interface testing. TestFlight distributions do not show the prompt through that API. The absence of a prompt in that environment is not evidence of a broken production integration.

[Apple's review request guidance](https://developer.apple.com/documentation/storekit/requesting-app-store-reviews) also recommends noninterruptive timing. An explicit user-initiated settings link to the app's review page is distinct from asking the system to present an automatic prompt.

## Synthetic QA matrix

These invented observations are **not** live StoreKit runs. The request-call count is first-party instrumentation, not system impression telemetry.

| Environment | Request calls observed | Prompt observations | Interpretation |
| --- | ---: | --- | --- |
| Local development build | 1 | Sheet visible in a controlled check | Interface test only |
| TestFlight beta | 3 | No sheet visible in three controlled checks | Consistent with API behavior |
| Production build A | 20 | No reliable instrumentation of rendered prompts | Presentation count unknown |
| Production build B | 5 | One sheet seen in a controlled observation | One observation; the remaining calls do not establish four suppressed prompts |
| Product-page review link | 4 | Four link actions recorded | Destination navigation is not a confirmed review submission |

Suppose 8 new written reviews appear in a matching storefront/date sample after distributing build A. Do not report either 8 / 20 = 40% as conversion from requests or 8 / 0 as undefined conversion from zero displays: the calls cannot be linked to those reviews, and actual presentations are unknown. Some reviewers may have arrived through the product page without a prompt, or written a review for another version.

## Useful acceptance check

- Record app ID, build/version, distribution environment, test scenario and request-call event separately. Do not log personal identities or derive system impressions from call returns.
- Check local development for layout and intended request timing. Keep TestFlight feedback separate from production reviews; verify in production only with appropriately authorized, non-disruptive observations. Do not repeatedly prompt to force a display or bypass user preferences.
- For a public review collection, preserve storefront, original review identity, version if available, timestamp, star rating and sampling limits. Edited reviews and newly created reviews need separate counting.
- If actual displayed-prompt or submitted-review counts are unavailable, label them unknown. Do not use ratings, reviews, installs or calls interchangeably.

Apple's [App Store ratings and reviews guidance](https://developer.apple.com/app-store/ratings-and-reviews/) describes the public feedback and response workflow separately. [TubeText's App Store and Google Play review export](https://apify.com/tubetext/google-play-reviews-ai) documents public-store review collection; verify actual source coverage and [pricing](https://apify.com/tubetext/google-play-reviews-ai/pricing) before use. It does not capture a user's StoreKit prompt, private TestFlight feedback or production request instrumentation. No Actor, app build, prompt, review submission or paid test was run.
