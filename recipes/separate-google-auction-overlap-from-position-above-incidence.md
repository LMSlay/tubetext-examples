# Google Ads Auction insights: overlap is not position-above frequency

A competitor that ranks above you on most shared impressions may appear alongside you only occasionally. A second competitor can rank above you less often on shared impressions yet account for more observed above-you events. That is a reason to review the denominator before selecting brands for creative research.

Google's [Auction insights documentation](https://support.google.com/google-ads/answer/2579754?hl=en-US) defines Search overlap relative to your shown ads, and the other advertiser's position-above rate relative to occasions when both ads appeared. The report has eligibility and activity thresholds; the metrics are not the entire competitor's advertising history.

## Synthetic Search report with exact counts

Suppose you had 1,000 eligible-for-this-comparison **observed own impressions**, not 1,000 eligible auctions. Assume the same account scope, period, device filters and full unrounded denominators for the following invented data.

| Other advertiser | Own impressions | Shared impressions | Overlap | Other advertiser above you, shared impressions | Position above rate |
|---|---:|---:|---:|---:|---:|
| A | 1,000 | 600 | 60% | 120 | 20% |
| B | 1,000 | 100 | 10% | 80 | 80% |

The position-above column makes B look like the more frequent higher-position competitor. But on the own-impression denominator:

- A: 600 / 1,000 × 120 / 600 = 12%, corresponding to 120 events.
- B: 100 / 1,000 × 80 / 100 = 8%, corresponding to 80 events.

This derived descriptive rate is **not** Google's outranking share, impression share or probability of winning an eligible auction. It excludes occasions when you did not show. Google defines outranking share differently; do not reconstruct it from these two percentages.

For the same reason, don't add 120 and 80 and call the sum 200 unique search impressions: some search results can include both competitors. With only the exact pairwise counts in this fiction, the distinct own impressions with at least one of those two competitors above are between 120 and 200 (12–20%); the exact joint overlap is unknown.

## Validate before selecting the creative shortlist

1. Keep campaign, report dates, Search scope and device segment fixed. Compare the same observation universe; do not multiply across different reports.
2. If reported percentages are rounded, label the derived count approximate. If a rate is omitted or suppressed, do not substitute zero. A complete exact zero-overlap cohort cannot supply a defined conditional position-above rate.
3. Treat the advertiser domain as a research clue, not verified ownership of a particular asset. Check the advertiser identity separately.
4. A competitor ranking above you does not prove its spend, conversions, ROAS or why it ranked there. [Google's Ad Rank definition](https://support.google.com/google-ads/answer/1752122?hl=en) describes multiple contributing factors, not just bid or creative.

For public video-creative hypotheses, [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) can analyze supported public video ads for a verified brand or domain, with hook, offer, CTA and shot information. A public video from that brand is not necessarily the Search ad from the auction report. It cannot certify the competitor's private bids, placements, impressions or conversion economics. Use separate, authorized own-account metrics for performance measurement.

TubeText Labs maintains the linked Actor. This is an original synthetic calculation, not actual campaign reporting, account access, a bidding recommendation or a live Actor run. Consult Store pricing before running any new analysis.
