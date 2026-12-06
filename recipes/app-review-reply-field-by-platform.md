# Compare app review replies only where the export measures them

An app-review export can include written reviews from both Google Play and the Apple App Store without collecting developer replies from both. A blank in an unmeasured field is **unknown**, not evidence that a developer ignored a review.

## Build a denominator that matches the data

1. Keep the store, store-specific app ID, storefront, collection time and sample limits for every export. Use separate cohorts even if the publisher, app name, and date window match.
2. Check which store's reply field the collector documents. [TubeText App Reviews API](https://apify.com/tubetext/google-play-reviews-ai) documents reviews from both stores, but its product description identifies developer replies as a Google Play field. The [shared output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) lists an optional `developerReply`; optional does not mean cross-store support.
3. For a supported, successfully collected sample, count observed reply text in the numerator. Use the captured reviews with measurable reply coverage as the denominator, and report collection errors, unknowns and exclusions separately. If your data cannot distinguish absent replies from incomplete collection, call the figure **observed reply coverage in the export**, not a support response rate.
4. If you need an iOS reply metric, use a separately verified source that actually exposes the reply for that storefront. [Apple documents public developer responses](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/respond-to-reviews/). It doesn't follow that the public collector above returns those responses. Keep any owner-only pending response separate from public observations.

### Static check

| Store | Captured reviews | Observed replies | Appropriate summary |
| --- | ---: | ---: | --- |
| Google Play | 100 | 27 | 27% observed reply coverage in this sample, assuming collection succeeded |
| Apple App Store | 80 | Not measured | No iOS reply coverage estimate |

Don't report **27 / 180 = 15%** as cross-store coverage. The iOS denominator belongs to review-text analysis, not this reply report. Likewise, these counts say nothing about reply speed, purchases, or the full store population. This is a synthetic example; no Actor or store account was used, and Actor runs can incur charges.
