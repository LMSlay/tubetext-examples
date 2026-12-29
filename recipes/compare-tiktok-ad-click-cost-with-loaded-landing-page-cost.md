# Compare TikTok ad click cost with loaded landing-page cost

A video with inexpensive clicks may create fewer successfully loaded visits than a second video with higher click cost. Before ranking the creative, compare the same traffic-stage metrics and determine which destination each ad actually opens.

## Separate the three measurements

TikTok's [Landing Page View documentation](https://ads.tiktok.com/resources/help/article/landing-page-view?lang=en&redirected=2), revised November 2026, describes a TikTok-calculated traffic metric that requires an ad click and a successfully loaded destination. This can include a site outside TikTok or an Instant Page. It is not the same as advertiser-supplied Pixel or Events API Page View/View Content events. Multiple pages browsed during one visit can result in multiple website page-view events without multiple TikTok landing-page views.

For a valid comparison:

1. Export the same dates, timezone, currency, ad ID, promotion type, placement scope, spend, destination clicks and Landing Page View fields from the authorized ads account. Check field definitions and whether they are available for each row. Do not use all social interactions as destination clicks.
2. Separate Instant Page traffic from completed visits to your own external site. Confirm the exact published destination and redirect path. An Instant Page load alone does not prove someone visited the advertiser's site afterward.
3. Keep optimization goal and reporting metrics separate. TikTok's [ad-group setup guide](https://ads.tiktok.com/resources/help/article/how-to-set-up-an-ad-group-with-the-optimization-goal-landing-page-view) documents an optional Landing Page View optimization goal for Traffic campaigns; the metric can also be included in a report of ad groups not using that goal. Check the actual current configuration. The same guide says its Split Test feature is not compatible with that goal as of November 2026. Do not assume a randomized test from separate ad groups.

## Fictional equal-spend example

Assume both videos direct to equivalent external website routes, with matching reporting scope and no missing fields. The following counts are invented.

| Video | Spend | Destination clicks | Landing-page views | Website page-view events | Cost/click | Cost/loaded visit |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | $120 | 240 | 60 | 180 | $0.50 | $2.00 |
| B | $120 | 120 | 100 | 130 | $1.00 | $1.20 |

A looks cheaper using cost per click, but B provides more measured loaded visits with the same spend. A's loaded-visit/click ratio is 25%; B's is approximately 83%. This is a rough diagnostic for aligned counts, not a unique-person conversion probability. Website page-view events are not a substitute denominator; repeated browsing can make them exceed landing-page views. Missing or zero denominators produce an undefined cost, not a free visit.

In this example, investigate A's URL, mobile rendering and load performance, connection conditions, and audience/delivery mix before blaming its hook. For Spark or other ad types, [TikTok's reporting-discrepancy guide](https://ads.tiktok.com/resources/help/article/discrepancies-with-third-party-click-metrics?lang=en) also explains how the available interaction paths and measurement definitions can differ. Avoid treating a cross-system difference as evidence of fraudulent clicks without independent support.

A loaded visit is not a purchase. Use authorized confirmed conversion events and net revenue, refunds, ad spend and actual operating costs to evaluate the business outcome.

## Where TubeText fits

For an authorized selection of video URLs, [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/input-schema) documents support for direct TikTok video inputs as well as other sources. The [output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) includes hook, angle, offer, CTA, transcript and shot descriptions. Those fields help check whether the creative sets a plausible expectation for the destination; they are not actual private Ads Manager clicks, LPVs, load telemetry, conversion counts or evidence of causation. Join any authorized aggregate performance export to the correct creative revision; do not infer it for competitors from public videos.

Use existing exports first. This is a static screening worksheet, not a live campaign, page-load test, Pixel implementation or paid Actor run.
