# When an ad is missing from the next Meta Ad Library export

A creative was in Monday's export and is absent on Friday. Before saying the advertiser stopped it, check whether the same ad was looked for under the same scope.

1. Use the [Meta Ad Library](https://www.facebook.com/ads/library/) ID and the advertiser Page ID, not the brand name or a video download URL. Compare timestamps, country, active-only setting, ad type and result limit. Keep the direct source link with each record.
2. In the [TubeText export](https://apify.com/tubetext/meta-ad-library-videos), an `error` indicates a collection or advertiser-resolution failure. A `no_ads` result is scoped to that page, country and filters. Neither is a status check on each previously seen ad.
3. If an otherwise successful export hits its limit, a missing ad might just be outside the returned rows. Mark it **not observed in this export**. If you need to confirm inactivity, check the exact ID in the source and record the observed status and time. If the exact status is unavailable, leave it unresolved.

**Fictional example:** Monday and Friday each return 30 items, the configured limit. Ad A appears on Monday only. The evidence supports one positive sighting and one absence from a bounded list; it does not tell you when Ad A stopped, how many impressions it got, or whether it was profitable.

No live ad or Actor run was checked for this example. Use the [published pricing](https://apify.com/tubetext/meta-ad-library-videos/pricing) to plan any new export; both delivered-ad and applicable search or start charges can matter.
