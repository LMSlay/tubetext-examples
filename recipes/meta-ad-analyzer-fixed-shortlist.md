# Analyze a fixed shortlist from a Meta Ad Library export

If you want to review ten specific ads, shortlist them before handing off the export. The analyzer's **Max ads per brand / dataset** field isn't a ten-row limit in dataset mode.

1. Keep the original export. In a separate shortlist record the capture date, selected country and advertiser page, Ad Library ID when available, raw destination and the video link you intend to review. Mark missing or expired video links instead of replacing them with different ads.
2. Pass only the selected records. The [Video Ad Analyzer input schema](https://apify.com/tubetext/video-ad-analyzer/input-schema) documents two relevant paths: a list of supported video links in `adUrls`, or an ad library dataset in `datasetId`. Links alone don't carry the original row's ad copy or destination. If you want that context with the dataset path, use a dataset containing only your shortlisted rows. The default of 10 lets the analyzer **read up to 200 rows** from a supplied dataset; it doesn't promise ten analyses or a total bill.
3. Keep the shortlist next to the analysis. The [analyzer output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) shows `videoUrl` and `status`; don't assume it preserves every original Ad Library ID. Match using an unambiguous source mapping, not output order. If the mapping is unclear, flag it for review.

## Static example

| Source ad | Selected media | Raw destination |
| --- | --- | --- |
| demo-01 | clip A | English offer |
| demo-02 | clip A | Spanish offer |
| demo-03 | clip B | English offer |

There are three ad records and two selected clips. The [analyzer documentation](https://apify.com/tubetext/video-ad-analyzer) describes skipping a video that duplicates one already in the run. If only one analysis is returned for clip A, retain both ad records. The video observations can refer to the same clip, but the two destinations and their offers stay separate. If clip B is unavailable, mark it unavailable instead of assuming it was analyzed.

Check the [current Pricing tab](https://apify.com/tubetext/video-ad-analyzer/pricing) before running, and the source scraper's pricing if you fetch ads separately. Count successful, usable analyses separately from ads collected. Neither count measures spend, conversion or the quality of a competitor's ad. This made-up shortlist was not run against either Actor.
