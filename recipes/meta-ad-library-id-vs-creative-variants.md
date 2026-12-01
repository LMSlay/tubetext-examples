# A Meta Ad Library ID is not a count of creative versions

If a public ad shows two copy entries under one Library ID, do not count that as two campaigns or conclude two variants were served to the same audience. [Meta's Archived Ad reference](https://developers.facebook.com/docs/marketing-api/reference/archived-ad/) says unique text entries can come from ad versions **or** carousel cards. The snapshot link displays the archived ad, not a delivery report for each possible combination.

| Fictional observation | Defensible note |
| --- | --- |
| Archive ID 101 shows two body-text entries and one observed video | One observed archived ad, two copy entries, one video observed. The reason for the two entries is not verified. |
| Archive ID 102 shows the same video with a different offer | Keep both ad records. Reuse the video-only notes if the media is verified to match, but compare the offer and call to action separately. |
| ID 101 looks different tomorrow | Save a new dated observation. Meta [documents](https://business.secure.facebook.com/ads/library) that updates may take up to 24 hours to appear in the library; do not infer an exact change time from the export. |

Record the Library ID, observation time, country/filter, snapshot URL and what you could actually see. Keep a separate identifier for the video you are allowed to analyze, plus links back to the ad records. Do not match separate text arrays by position unless your source explicitly maps the entries. Do not infer impressions by variant, CTR, ROAS or a winning version from an archived snapshot.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents hooks, offers, CTAs and shot breakdowns for videos analyzed. Analyze a [fixed, rights-cleared shortlist](meta-ad-analyzer-fixed-shortlist.md) rather than assuming one record exposes all combinations. Follow Meta's archive and storage terms when handling creative, and check usage pricing before sending videos to any service.

TubeText Labs maintains the linked Actor. These rows are synthetic; no ads, exports, campaign results, or Actor runs were tested.
