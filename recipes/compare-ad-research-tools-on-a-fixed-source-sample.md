# Compare ad-research tools on a fixed source sample

A large creative-library result count is not the same as a usable, current research set. If you are considering switching tools because references look outdated or the analysis workflow is slow, measure both tools against the same independently selected examples. This is a manual acceptance checklist, not a test report for any provider.

## Build the denominator before opening the tools

1. Choose one verified advertiser, one source, one serving region, one source-visible date range, and video format. Use the same filters for both tools. Google’s [Ads Transparency Center](https://adstransparency.google.com/) supports advertiser and region/date lookup; its [official introduction](https://blog.google/innovation-and-ai/technology/ads/announcing-the-launch-of-the-new-ads-transparency-center/) explains the last-shown date and ad format.
2. In the source, manually record a small set of distinct creative IDs, source links, source-visible last-shown dates, region and UTC observation time. Keep only eligible, confirmed source rows in the denominator; retain excluded and uncertain rows in a separate log. Do not use the tool under evaluation to define the reference set.
3. At a comparable time, look for the exact IDs under the same scope in each tool. Record whether the creative is found, whether its media can actually be reviewed, whether dates agree, and the time spent. A matching title or thumbnail is not sufficient proof of identity.

The source itself may have gaps; this is a bounded sample of public references, not a census of all ads. Do not bypass access restrictions or retrieve protected media.

## Worked example (fictional)

Reference snapshot: December 27, 2026; US video creatives with source-visible last shown December 14–27 inclusive. Letters are invented IDs, not real campaigns.

| ID | Source state | Source last shown | Tool X | Tool Y |
|---|---|---|---|---|
| A | Eligible | Dec 20 | Found, playable, Dec 20 | Found, playable, Dec 20 |
| B | Eligible | Dec 22 | Found, not playable, Dec 22 | Not found |
| C | Eligible | Dec 23 | Not found | Found, playable, Dec 23 |
| D | Eligible | Dec 24 | Found, playable, Dec 16 | Found, playable, Dec 24 |
| E | GB, outside scope | Dec 24 | Found | Found |
| F | Source unavailable, eligibility unknown | Unknown | Found | Not found |

Four rows are independently confirmed eligible. E and F stay in the audit log, but neither is counted as a missed eligible creative.

| Check | Tool X | Tool Y |
|---|---:|---:|
| Exact IDs found / eligible | 3/4 | 3/4 |
| Actually reviewable videos / eligible | 2/4 | 3/4 |
| Agreeing visible dates / matched IDs with dates | 2/3 | 3/3 |
| Missing eligible IDs | 1 | 1 |

In this example, equal ID coverage hides a difference in usable coverage. D merits investigation: X reports an older last-shown date than the observed source. That is a date disagreement, not a measured eight-day ingestion delay, proof of campaign performance, or proof that a provider is systematically stale. Check the time zone, query region, capture time, and later source updates before attributing the difference. B is a media-access problem, not a missing ad. C is a missing-in-this-query result, not evidence that the provider never indexed it.

## Use the same verified set for creative analysis

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents advertiser, region, existing ad video links (`adUrls`) and dataset input (`datasetId`) on its [input schema](https://apify.com/tubetext/video-ad-analyzer/input-schema). Its public example includes source creative identification, `firstShown`, `lastShown`, `transparencyUrl`, `videoUrl`, and an analysis status. Use these where returned to reconcile the analysis with your reference inventory. For an ad-library dataset, preserve the original creative ID and source link in your own audit sheet, and never infer missing dates from analysis time. The Actor supports hook, offer, CTA and other creative analysis; it is not an independent guarantee that the upstream library contains every campaign. If a link is inaccessible, keep the row as inaccessible instead of substituting a similar creative.

Review only media you are authorized to use, and create original briefs rather than copying another advertiser’s creative. If you run a paid comparison later, record actual total charges, successful, source-matched and usable rows, and hands-on review time. Divide total cost by the number of usable analyzed rows, not by the tool's search-result count. Read current pricing: start and fetching charges can apply even without a successful analysis. The example above contains no real run, billing result, measured latency, coverage guarantee, or claim about advertiser spend, CPA or ROAS.

Decide whether to renew or switch only after the same bounded test is repeated across several representative advertisers and dates. Separate product UX, library coverage, media availability, and analysis quality instead of treating all of them as one “freshness” score.
