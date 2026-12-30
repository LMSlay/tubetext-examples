# Reconcile Google Play ads-targeted custom listing metrics with ad group scope

A campaign can advertise an Android app and send some people to a custom store listing. A listing report will not necessarily match the entire campaign's advertising totals. Before changing a listing or blaming the video creative, compare metrics at their own scope.

## Identify which listing could actually serve

[Google Play's custom store listing help](https://support.google.com/googleplay/android-developer/answer/9867158?hl=en-en) describes targeting by country, search terms, custom URL, user state and ads. For ads-targeted listings, approval and association with an app campaign are required; data can also be missing when a listing lacks enough impressions for a report breakdown.

[Google Ads' custom store listing guidance](https://support.google.com/google-ads/answer/16742242?hl=en-20) describes associating a custom listing with an app ad group. It notes that ad clicks and Play store-listing visitors are different metrics; a completed video viewing may also lead to a custom listing. The two help pages describe available inventory using different terminology (Google Play mentions AdMob, Google Ads mentions Google Display Network). Both indicate restricted inventory rather than all campaign traffic. Verify current eligible delivery surfaces in the actual account instead of assuming every ad or every Play search uses the custom page.

These pages also clarify that more than one ad group can target the same custom listing and that an ads-targeted listing normally takes precedence over a country-targeted listing. A public app URL without the custom listing parameter is not evidence of which listing an ad viewer saw.

## Keep distinct observations

Preserve in the owner's authorized exports:

- Campaign and ad-group IDs, date window, attribution action used, ad clicks and conversions.
- Custom listing ID, approval status, linked ad groups and active period, available visitor and acquisition data.
- Separate public-review sample: package ID, dates, country/language requested, rating, text, available version and exact theme criteria.

Compare compatible scopes. For shared custom listings, do not allocate its aggregate metrics to a single ad group without separately reported attribution. [Play Console's growth help](https://support.google.com/googleplay/android-developer/answer/9859173) directs campaign ad impressions and conversions to Google Ads, not Play Console.

## Fictional numbers for an app install campaign

| Observation | Scope | Count |
| --- | --- | ---: |
| Google Ads clicks | entire campaign | 1,000 |
| Google Ads tracked conversions | entire campaign | 210 |
| Google Ads clicks | ad group G1 | 300 |
| Google Ads tracked conversions | G1 | 80 |
| Play store listing visitors | listing L1 (linked only to G1) | 350 |
| Play store listing acquisitions | L1 | 70 |
| Play breakdown L2 | listing shared by G2 and G3 | not shown |
| Public reviews matching a confusing paywall theme | 60 collected reviews | 12 |

For these invented rows, the reported conversion-per-click ratio at G1 is 80/300 = 26.7%. This is an arithmetic ratio, not a claim about Google's exact conversion-rate metric or its denominator. The listing acquisition share using the corresponding Play listing visitor/acquisition metrics is 70/350 = 20%. Do not divide G1 conversions by listing visitors, or L1 acquisitions by whole campaign clicks.

The difference between 350 visitors and 300 clicks is not evidence of exactly 50 engaged views or of duplicated traffic. Metric definitions differ; the data do not reconcile one-to-one. Similarly, 80 tracked ad conversions and 70 listing acquisitions do not prove 10 missing installs. L2 is a missing breakdown, not a measured zero, and cannot be assigned to G2 or G3.

The public-review sample's paywall theme share is 12/60 = 20%. That result concerns the collected review sample, not L1 conversions, users who saw an ad, or paying users. No review was linked to a particular custom listing in this example.

## Diagnose before making creative changes

1. Check the listing's approval, correct linked app/ad group, and applicable date period.
2. Verify whether there is an available report breakdown and that the listing is not shared across unrelated reporting scopes.
3. Compare ad and Play numbers within their respective definitions. Record data gaps instead of imputing zero.
4. Use public review themes as hypotheses. If a screenshot promises an accessible feature or price, check the actual listing revision and authorized user-flow evidence before assigning a reported problem to that listing.
5. For a causal claim about a changed creative or listing, obtain an appropriately scoped experiment or comparable controlled evidence.

The [TubeText Google Play Reviews Actor](https://apify.com/tubetext/google-play-reviews-ai) documents bounded collection of public Android reviews by app, location/language request, star filter and date, with available app version and optional AI insights. The [input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema) can guide a consistently scoped review sample. It does not access private Play acquisition reports, ad-group linkage, custom-listing revision exposure, campaign conversion history, or the reviewer-to-ad identity. The example covers Android; no iOS collection is assumed.

Static workflow with fictional data only. No ad campaign, custom listing, Play Console account, or Actor was run or modified.
