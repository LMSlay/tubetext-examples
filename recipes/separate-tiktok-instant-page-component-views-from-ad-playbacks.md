# Separate TikTok Instant Page component views from ad playbacks

An in-feed video ad and a video embedded inside the Instant Page are different placements. A report of views on the page's proof video does not measure the opening hook of the ad that brought someone there.

## 1. Export two distinct reporting grains

For an authorized ad account, keep the campaign/ad IDs, creative revision, reporting dates, time zone, impressions and destination clicks together. In TikTok Ads Manager use Analytics > Custom reports and select Page ID or Component ID for the Instant Page report. Keep page ID and the page revision with the component ID. The platform requires a distinct component name when building a page for its component-level metrics to appear. Unnamed or unreported components are missing data, not zero.

TikTok documents successful on-platform page loads as visits, not deduplicated people. Onsite CTA counts accumulate clicks across all buttons on that page. Video component view and quartile counts exclude replays, while its average watch-time measure can include replay time. See [Instant Page reporting](https://ads.tiktok.com/resources/help/article/about-reporting-for-instant-pages?lang=en) and [video play metrics](https://ads.tiktok.com/resources/help/article/video-play).

## 2. Worked example (fictional, not an ad account or Actor run)

Assume a single ad points to one unchanged Instant Page for a matched reporting interval. No other traffic sources are included in this example.

| Campaign/ad and page metrics | Count |
|---|---:|
| Ad impressions | 10,000 |
| Ad destination clicks | 500 |
| Successful onsite page views | 420 |
| Onsite CTA button clicks across the page | 510 |

Destination CTR = 500/10,000 = 5%. Onsite page views / ad destination clicks = 420/500 = 84%, a descriptive visit-to-click ratio in this illustrative matched scope, not a linked individual-level load rate. Onsite CTA clicks / page views = 510/420 = 1.214 clicks per visit. This can exceed one because visitors can click more than once. It is not a 121.4% conversion rate or 510 distinct customers.

| Page component | Duration | Views | Views at 100% | Completion per component view |
|---|---:|---:|---:|---:|
| Proof demonstration (named ID A) | 20 s | 300 | 180 | 60% |
| Product walkthrough (named ID B) | 12 s | 150 | 120 | 80% |
| Unnamed video (no report) | 10 s | unavailable | unavailable | unavailable |

Component A and B together have 450 counted views and 300 counted 100%-views. The weighted completion ratio of those two reported components is 300/450 = 66.7%, not the unweighted mean of 70%. It excludes the unreported component. The denominator is component starts/views, not page visits, and the 450 views can exceed the 420 page visits because more than one component can be viewed on a visit. The ratio 300/420 does not describe how many visits completed a video. Comparing different durations or locations on the page can suggest questions, but does not establish which video caused a purchase.

## 3. Join content evidence without fabricating performance

Use a separate creative inventory for the ad video and each page component that you have permission to analyze. Include the original asset reference, revision, placement, duration, hook, visible evidence, offer and CTA. Do not assume a page video is the same file as the in-feed ad. The [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) can help describe supported video creatives; it does not retrieve private Instant Page component reports, deduplicated visitors or another advertiser's conversions. Use authorized export data for these reports and identify which exact asset each component represents.

Keep missing asset mappings unresolved instead of joining by title alone. Separate an observed content feature from a test result, and use your own authorized purchase or lead data to measure outcomes. Do not equate repeated onscreen claims, a high completion percentage or CTA clicks with net profit.

Static educational example only. No private campaign report, actual traffic, ad spend, video collection or Actor run is shown.
