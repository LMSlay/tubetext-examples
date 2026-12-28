# Check Performance Max asset metrics before summing creative results

Suppose you add video-hook labels to an authorized Google Ads export. Individual assets can appear together in one delivered ad, so the asset rows are not independent delivery records.

[Google's asset-level metrics guidance](https://support.google.com/google-ads/answer/16259414) explains that an impression containing several assets is recorded against each of those assets. Individual asset impressions, clicks and costs therefore need not reconcile by summation to asset-group totals. Asset-level cost and conversion ratios describe combinations in which an asset appeared, not its isolated causal performance. Google's [Performance Max asset group reporting guide](https://support.google.com/google-ads/answer/13872527?hl=en) also describes combination previews; a list of top combinations is not a complete impression ledger.

## A fictional reconciliation

Imagine one group delivers 100 ads, each containing a video, headline and CTA asset. Assume a hypothetical report with these asset-level impression values:

| Asset | Role | Impressions |
| --- | --- | ---: |
| Video V1 | Product demonstration | 60 |
| Video V2 | Problem-first hook | 40 |
| Headline H | Shared headline | 100 |
| CTA C | Shared call to action | 100 |
| Sum of all asset rows | Asset appearances | 300 |
| Group's independently reported total | Ad impressions | 100 |

The 300 appearances do not mean 300 ads were delivered. Even if these fictional video-only rows happen to sum to 100, that equality is not a general allocation rule. Some formats show different types or numbers of assets. The example's precise assumptions are not a statement about which combinations Performance Max will actually serve.

## Keep content analysis and delivery evidence apart

1. Use the exact video asset ID or an authorized file version to label the observed hook, proof, offer and CTA. Keep unmatched IDs and unknown cuts separate.
2. For total results, obtain the authorized asset-group or campaign report, with the same date range, attribution settings and network scope. Reconcile using a single reporting level; do not add the group total to its asset rows.
3. Use asset-level ratios as directional leads only. Do not allocate the whole group's revenue or conversions to every asset, then sum them by hook. A shared headline or audience may be involved in both combinations. Use an appropriately designed, authorized experiment for a causal claim.
4. Review top combinations as examples to understand what might accompany a video. Do not assume unlisted combinations never served, or that a preview proves a particular impression occurred.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/output-schema) documents content fields such as hooks, offers, CTAs and visual breakdowns. It does not provide an advertiser's private asset-group spend or conversion report. The figures above are invented; no ad account was accessed, and no Actor or campaign was run. Check [current pricing](https://apify.com/tubetext/video-ad-analyzer/pricing) before running analyses.
