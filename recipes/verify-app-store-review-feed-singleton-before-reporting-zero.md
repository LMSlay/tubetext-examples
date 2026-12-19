# Check a singleton App Store review feed before reporting zero reviews

A feed parser written for a list can silently discard a page whose only review is represented as an object. [App Review Triage #5](https://github.com/dinithiviranga/app-review-triage-agent/issues/5) calls for an offline fixture covering that case.

## Validate the response before counting it

1. Verify the expected app, storefront, page and response format. Treat a failed request, HTML response or malformed JSON as a collection failure, not zero reviews.
2. For an expected JSON feed, normalize a legitimate entry object to a one-element list. Keep a list as-is. A missing key or wrong type is a separate state unless your established feed contract explicitly defines it as empty.
3. Validate each item as a review using the actual feed schema. Don't count feed-level metadata or skip the first item by position. Preserve the source identifier when present. Record rejected items and reasons rather than silently throwing them away.
4. Report valid review rows and pages checked. A zero-row result for one valid page is not evidence that the app has no reviews in the storefront.

## Offline acceptance cases

| Fixture | Expected result |
| --- | --- |
| One valid entry object | One usable review, not zero. |
| A list with two valid entries | Two usable reviews before deduplication. |
| Valid feed with an explicit empty list | Zero observations for that page only. |
| Unknown entry shape or source error | Collection/parsing problem; retry policy separate. |
| A mixed list with metadata and one valid review | One review and a separate skipped-item reason. |

If the collection came from the [TubeText App Store and Google Play Reviews Actor](https://apify.com/tubetext/google-play-reviews-ai/input-schema), check the selected storefront and documented sample limit before comparing counts. Its exported dataset isn't Apple's raw feed and does not change your local parser. The examples use fictional records; no store or Actor was contacted for tests.
