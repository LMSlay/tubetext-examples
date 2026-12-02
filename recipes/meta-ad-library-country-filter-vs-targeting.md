# Compare Meta Ad Library countries without guessing a competitor's targeting

Use the country filter to record where an ad is visible in the library. Do not translate that filter into an advertiser's campaign settings. [Meta Ad Library](https://business.secure.facebook.com/ads/library) distinguishes active ads from additional transparency categories; coverage and available fields depend on the category and location.

## Build a repeatable comparison

1. Pick the same advertiser page, ad category, and status in both countries. Capture the filters and the observation time. Save the ad reference and exact library ID when shown. Keep the original text separate from a reviewer translation.
2. Match the same ID before comparing the copy. Different IDs can still use the same creative, so preserve the observed ID-level result before grouping similar videos. Check language, currency, offer terms and landing URL against the actual records.
3. Record `observed` or `not observed under these filters` for each country. A missing result can reflect status, filters, limits, or the time you looked; it cannot prove an advertiser excluded that country. A match does not supply its budget, audience configuration, or results.

| Fictional comparison at one observation time | US | Canada | What can you say? |
| --- | --- | --- | --- |
| Same ad A, same active-status filter | Observed | Observed | The library surfaced this ID in both checks. |
| Ad B, same advertiser and filters | Observed | Not observed | Keep the scope of the Canada check; do not report “Canada excluded.” |

For a scoped export, [TubeText Meta Ad Library Video Ads](https://apify.com/tubetext/meta-ad-library-videos/input-schema) documents country and other filters; keep each request's filters next to the results. See the [snapshot checklist](meta-ad-library-missing-from-next-snapshot.md) if an ID disappears later. This is a fictional comparison, not a verified campaign or Actor run.
