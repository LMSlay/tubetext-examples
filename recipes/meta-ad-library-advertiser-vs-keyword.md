# Meta Ad Library: searching an advertiser is not searching a keyword

I maintain TubeText. These examples are fictional and no Actor was run.

If a brand's name appears in an ad, that doesn't necessarily mean the brand ran the ad. A dealer, reseller, or competitor might mention it. Conversely, an advertiser can run an ad whose creative doesn't say its name. Start by deciding which set you need.

| Question | Search to start with | What to preserve |
| --- | --- | --- |
| What creative is this particular page using? | Select the advertiser in [Meta Ad Library](https://business.facebook.com/ads/library). If similarly named pages appear, verify the exact page before collecting rows. | Advertiser page ID (where available), ad ID and observed country/filters. |
| Who is advertising around a product category or phrase? | Search the keyword across advertisers. | Search phrase, each matching advertiser page, ad ID and observed country/filters. |

For example, a retailer's paid ad may say “Northwind trail shoes,” while the fictional Northwind brand's own campaign might simply say “Built for the first mile.” Searching the phrase and selecting the Northwind page answer different questions. A retailer might also be an authorized stockist; page identity alone doesn't establish the brands' commercial relationship.

For a consistent comparison, keep country, ad category, active status, format, and observation time aligned. If you're counting unique results, use an ad ID within the same source and preserve the search term separately; the same ad can appear under several terms. If a page search returns no video ads, check whether the page and video-only scope were correct before concluding anything about all its ads. An observed ad is not evidence of spend, sales, or effectiveness.

[TubeText's Meta Ad Library input schema](https://apify.com/tubetext/meta-ad-library-videos/input-schema) documents a `brands` option (name, page URL, or page ID) and a separate `keywords` option across advertisers. Check the [pricing page](https://apify.com/tubetext/meta-ad-library-videos/pricing) before collecting more data. For country-related limits, see [country filter vs targeting](meta-ad-library-country-filter-vs-targeting.md).
