# Compare video-ad served impressions with co-viewed person impressions

Two video campaigns may look equally efficient until connected-TV group viewing is included in one report but not the other. Keep delivery costs and modeled person exposure in separate columns.

## Read the metric name before calculating cost

Google Ads' [impression definition](https://support.google.com/google-ads/answer/6320?hl=en) counts the display of an ad. Its [reach and frequency documentation](https://support.google.com/google-ads/answer/2472714?hl=en) explains that unique reach is modeled across devices and that, since April 2022, reach modeling includes people watching connected TV together. A total co-viewed impression estimate includes both the primary viewer and co-viewers. It is not only the extra viewers, and it is not deduplicated unique reach.

Reporting limits matter: reach may be missing below thresholds or in unsupported regions, most reach metrics are limited to 92-day reporting windows, and the newest days can be incomplete while modeling finishes. Use the exact metric names and scope supplied by the platform. [Reach Planner](https://support.google.com/google-ads/answer/9427120?hl=en) provides forecasts, not realized delivery or guaranteed outcomes; not every format supports its co-view forecasts.

## Fictional matched-period examples

These are invented aggregates for two hypothetical campaigns, using the same dates, geography, currency and cost scope. Assume the source confirms that the columns describe comparable report populations.

| Campaign | Spend | Served impressions | Total modeled person impressions incl. co-viewers | Modeled unique users |
|---|---:|---:|---:|---:|
| A, more connected-TV inventory | $600 | 100,000 | 135,000 | 70,000 |
| B, more individual-screen inventory | $660 | 120,000 | 126,000 | 80,000 |

| Derived comparison | A | B |
|---|---:|---:|
| Cost per 1,000 served impressions | $6.00 | $5.50 |
| Cost per 1,000 modeled person impressions | $4.44 | $5.24 |
| Cost per 1,000 unique users | $8.57 | $8.25 |
| Modeled person impressions per unique user | 1.93 | 1.58 |

Here B costs less per 1,000 served impressions and per 1,000 unique users, while A costs less per 1,000 modeled person impressions. Do not label the derived person-impression cost as actual billed CPM. Check [Google Ads bidding and reporting definitions](https://support.google.com/google-ads/faq/10286469?hl=en) and your own authorized billing report; charging may be based on different events depending on the campaign.

A's modeled additional person impressions relative to the served count are 35,000 in this controlled arithmetic fixture. Adding 100,000 to the already inclusive 135,000 would double-count the primary impressions. The extra 35,000 exposures are not necessarily 35,000 different people; neither the model nor the example identifies any co-viewer.

If the modeled A column is unavailable, leave its person-based costs and frequency blank. Do not substitute the served count, zero, or the campaign plan's forecast. Do not sum unique users across A and B because the populations may overlap.

## Use a consistent creative review table

- Freeze dates, campaign/placement/creative revision, reporting currency, spend scope, actual vs forecast and model coverage before comparing.
- Distinguish delivered impressions, co-view-adjusted exposure, unique reach, views, conversions and charged events. A view-length statistic or a public video count is not a replacement for any of the others.
- Segment TV and other screens where supported. Different viewing context and audience distribution can explain differences without a creative effect. A controlled matched-placement comparison and actual outcomes are required before attributing results to the hook.
- Use [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/output-schema) for observed content labels such as hooks, scenes, offers and CTAs on supplied or supported public videos. It cannot infer private advertiser spend, modeled co-viewership, unique reach, billed events or causal performance from the video itself.

Static educational calculations only. No live campaign, report, ad spend, Actor run or performance claim.
