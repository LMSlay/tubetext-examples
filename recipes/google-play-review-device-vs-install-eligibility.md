# A Google Play review names a device. Can it install the current build?

A review on a named handset is evidence about a review, not the current compatibility list. The [Google Play Developer review resource](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews) can include device metadata and app-version metadata for your production reviews. The [Play Console device catalog](https://support.google.com/googleplay/android-developer/answer/7353455) answers a different question: whether a model or its variants are supported by your app, taking account of the relevant published track and exclusions.

## Keep the evidence separate

| Question | Check | What to store |
| --- | --- | --- |
| Where did a reviewer report the symptom? | Their review, version and available device metadata | Captured date, reported variant if known, version if known, and the exact symptom |
| Is this model supported now? | Your app's current device catalog and distribution settings | Track, catalog status, check time, and relevant variant details |
| Can this particular customer install? | Their actual signed-in Play listing and matching device configuration | Observed result, not a guess based on common marketing names |

A marketing name is not a unique hardware configuration. If the device field is missing or a reviewer only says “the 2025 tablet,” keep the exact variant unknown rather than joining it to the closest name. If you do not manage the competitor's app, do not imply that you can see their owner-only catalog.

### Synthetic example

A review gathered in June reports a crash on “Northline Tab” with build 120. The owner's current July catalog shows build 135 excludes one hardware variant that uses the same marketing name. The review still belongs to the June feedback sample. It does not show whether the reviewer's device has that variant or whether it can install build 135. Record the underlying variant as unknown until verified.

[TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) helps collect public review text for a sample. Use it for what reviewers reported, not to inspect private Play Console settings or certify today's installation eligibility. No app, account, or Actor run was used in this example.
