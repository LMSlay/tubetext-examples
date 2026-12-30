# Check Performance Max search-term coverage before adding keyword segments

An advertiser can accidentally make Performance Max search terms disappear from a report while trying to add a keyword column. This does not demonstrate that the campaign stopped serving.

## Preserve the reporting grain

Google's [campaign criterion performance guide](https://developers.google.com/google-ads/api/performance-max/campaign-criterion-reporting?hl=en), updated December 2, 2026, distinguishes the campaign-level `campaign_search_term_view` from `search_term_view` at the ad-group level. For Performance Max, use the campaign-level view: its documented scope includes Performance Max and search-network campaigns. Adding keyword-related segments such as `keyword.info.text` to that view excludes Performance Max data. See also the [v26 CampaignSearchTermView reference](https://developers.google.com/google-ads/api/reference/rpc/v26/CampaignSearchTermView).

A matched keyword, the actual query that triggered an ad, and a modeled search category are different objects. [Search terms insights](https://support.google.com/google-ads/answer/11386930?hl=en) categorize search activity and may process metrics differently from the search terms report. Do not treat a category label as a literal keyword or evidence of the competitor's settings.

## Static reconciliation example

These invented observations assume the same advertiser account, date interval, currency, and conversion action. These are report-covered search-term metrics, not complete campaign totals.

| Campaign | Type | Unsegmented report spend | Unsegmented conversions |
|---|---|---:|---:|
| A | Search | $300 | 15 |
| B | Performance Max | $200 | 8 |
| Total | Combined covered scope | $500 | 23 |

The combined covered-scope CPA is $500 / 23, or $21.74.

A second export adds a keyword-related segment. Campaign B is now absent. Assuming the Search rows still reconcile to $300 and 15 conversions, the new export totals $300 and 15 conversions, or $20 CPA. The apparent spend drop is 40%, and the apparent CPA improvement is 8%, but the reports do not share the same scope. On the matched Search-only scope, spend and conversions did not change. Campaign B's performance in the second export is **not reported**, not $0 or zero conversions.

If calculating a keyword-level report, keep it separate. Show which campaign types were actually returned, identify missing IDs, retain the unsegmented campaign report, and reconcile only the common reporting cohort. Do not invent keyword labels for campaigns excluded by the segment, allocate absent rows to a generic keyword, or fill them with zero.

## Use public video-creative observations as hypotheses, not performance data

The [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents brand, domain, advertiser IDs or permitted media links as inputs—see its [input schema](https://apify.com/tubetext/video-ad-analyzer/input-schema). Its [output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) lists creative and advertiser identifiers and optional content analysis such as `hookText`, `angle` and `offer`. Those fields can help describe the creative that was observed. They do not reveal actual search queries, matched keywords, campaign targeting or conversion economics in the competitor's private account.

Keep two separately sourced worksheets: an authorized performance report (reporting resource, API version, segments, date, campaign type, cost and chosen conversion action), and a public creative inventory (source, advertiser and creative identity, observation time, available content fields). Join only your own known creative-to-campaign mapping when authorized; label public creative themes as hypotheses, not keyword performance or competitor CPA.

This is a static reporting illustration, not a live Google Ads API response, Actor execution, experiment, or campaign adjustment.
