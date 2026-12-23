# Keep App Store platform rating scope separate from app ID

An app offered as a universal purchase can have one Apple app identifier and versions for different platforms. A rating shown on one device is not automatically an independent set of ratings from the other devices, and a written review export is not an export of all star ratings.

## Check the scope before combining results

Apple's [Add platforms documentation](https://developer.apple.com/help/app-store-connect/create-an-app-record/add-platforms/) explains that a universal-purchase app can share its Apple ID across platform versions. It also explains that ratings and reviews do not migrate from an old product page if a separately recorded app is removed and another platform is added to the remaining app.

In the [Ratings and reviews overview](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/ratings-and-reviews-overview), Apple says iOS apps using the specified WatchKit or Messages frameworks share ratings across iPhone, iPad, Apple Watch and iMessage. The rule does not make all four displays independent surveys. The same documentation distinguishes ratings by storefront. The [platform selection documentation](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/view-ratings-and-reviews/) also says tvOS supports ratings but not written customer reviews.

[TubeText App Reviews](https://apify.com/tubetext/google-play-reviews-ai) describes public review collection for Google Play and the App Store. The [public output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) includes fields such as `appId`, `rating`, `text`, `date`, `appRating` and `ratingsCount`. It does not document a comprehensive Apple hardware-platform rating breakdown or a reliable device identity per reviewer. Do not assume a returned app ID or a text sample tells you which device all ratings came from.

## Fictional example

All identifiers, ratings and counts below are invented. Assume the reviewer has independently checked the actual platform and storefront scope in authorized records. This is **not** a sample Actor response.

| App record | Display or platform | Storefront | Rating | Ratings displayed | Scope verified |
|---|---|---|---:|---:|---|
| A | iPhone | US | 4.4 | 1,000 | Shared iOS companion rating |
| A | iPad | US | 4.4 | 1,000 | Same shared scope |
| A | Apple Watch | US | 4.4 | 1,000 | Same shared scope |
| A | macOS | US | 3.9 | 120 | Native Mac platform record |
| A | tvOS | US | 4.1 | 42 | Ratings only; text unsupported |
| B (legacy) | macOS | US | 4.6 | 300 | Former separate product page |

The first three rows show the same scope, not 3,000 independent ratings. Retain one scope record with its 1,000 displayed ratings and preserve the three observations as provenance. Keep the native Mac and tvOS observations separate. The old app record B is historical, not part of A's current rating record. Identical scores by themselves would not prove that a scope is shared; the example assumes authoritative matching evidence.

The tvOS rating count does not mean 42 written reviews exist. An empty written-review collection is not automatically an extraction failure, and it says nothing about how many TV users experienced a problem.

## A reproducible intake checklist

- Store App Store identifier, requested storefront, observed platform context, source and observation timestamp. When platform context is unknown, mark it unknown instead of using a guessed device label.
- For shared rating scopes, choose a canonical record only after checking the app's distribution configuration and source.
- Keep star-only rating totals separate from collected written-review samples. Compare the same scope and period for repeat reporting.
- If a separate product becomes part of a universal purchase, retain its old identifier and observations separately. Do not backfill the new page with legacy ratings.
- If the question is about a platform-specific complaint, prefer actual review evidence mentioning the platform or first-party QA data. Device-specific prevalence and application-wide satisfaction require more evidence than a review sample.

This is a static scope-audit recipe, not a new platform selector or live Apple integration. No Actor, Apple account or App Store Connect API request was run.
