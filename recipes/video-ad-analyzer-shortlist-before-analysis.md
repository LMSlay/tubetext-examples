# Shortlist videos before passing a dataset to Video Ad Analyzer

If the brief calls for **up to ten videos**, make a ten-video input list first. Don't use the source dataset's row count or the analyzer's brand limit as the shortlist.

The [Video Ad Analyzer input schema](https://apify.com/tubetext/video-ad-analyzer/input-schema) documents that a dataset input can be read up to 20 times the `maxAdsPerAdvertiser` value. With the default of 10, that's a **read limit of up to 200 rows**, not a promise of ten completed analyses or a billing cap.

## Keep a crosswalk from source ads to selected videos

1. Start with the saved raw export. Keep each source record's Ad Library ID, where available, and its original copy, CTA and destination.
2. Select only the video references you intend to analyze and can access and use. Check for known duplicates and expired URLs. Don't assume two different signed URLs represent different cuts.
3. Submit just the selected URLs in `adUrls`, or only the intended rows in a separate dataset if you need dataset context. Leave other discovery inputs empty for this narrow pass. Remove anything that isn't needed in the new dataset.
4. Reconcile the output statuses and actual charged events. Missing, inaccessible or duplicate videos may mean fewer usable analyses. The [analyzer output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) lists an optional `adId` for dataset inputs; it doesn't promise to carry a Meta `adArchiveId` through, so keep the crosswalk independently.

## Example (fictional)

| Source ad IDs | Verified media reference | Reason to keep the source rows |
| --- | --- | --- |
| demo-A, demo-B | Video 1 | Same cut; different CTA or destination |
| demo-C | Video 2 | A separate cut |
| demo-D | No accessible video | Keep for ad-copy research, not for video analysis |

Here the video shortlist has two entries, while the source sheet retains all four ads. One analysis of Video 1 cannot establish which destination or CTA performed better.

Related: [Group Ad Library rows without losing creative variants](meta-ad-library-landing-page-vs-creative.md). This is a static input-preparation example, not a run, a guarantee of output count, or a statement of native chained fees.
