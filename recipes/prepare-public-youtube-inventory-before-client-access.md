# Prepare a YouTube channel review before client access

A public review can identify videos worth inspecting. It cannot tell you which video lost viewers at 30 seconds, or whether traffic fell after a thumbnail change. Keep the public inventory separate from questions to answer after the client grants access.

## Make a handoff the client can verify

1. Record the channel ID or canonical URL, collection time (UTC), the requested number of recent uploads, the number actually returned, and any known coverage limits. A recent slice is not a channel archive.
2. Keep one row per video ID. Save the visible title, public view counter and publication date when supplied. Distinguish missing values from zero. Do not merge by title, and do not compare raw cumulative views without considering upload age and format.
3. Write an owner-side question for each decision. Specify the report and dates, not a guessed diagnosis.

| Public observation (illustrative) | What to ask after access |
| --- | --- |
| An older tutorial has more lifetime views than a new tutorial. | Compare each video's first seven days of views, using the same format and comparable publishing cohorts. |
| The public title differs from the one in an earlier client brief. | Confirm when it changed. Inspect impressions and click-through rate over the corresponding owner-side period before blaming the new title. |
| A video has many views but viewers ask the same question in comments. | Review the requested section and check the owner's audience-retention report. Public views do not tell you where people stopped. |

If the client wants a first pass over several channels, [TubeText YouTube Channel Analytics](https://apify.com/tubetext/youtube-channel-analytics) documents public channel stats and the latest `recentVideos` uploads with views and age. Check current pricing, requested scope and actual output. It does not provide access to the client's private reports, and this example does not run the Actor.

For exact report windows, source-of-traffic breakdowns and retention use [authorized YouTube Analytics](https://developers.google.com/youtube/analytics/reference/reports/query). The API may return data only through the last day with all requested metrics available; note that cutoff rather than filling the tail with zeros. Public counts are not unique viewers. Follow [YouTube's API data policies](https://developers.google.com/youtube/terms/developer-policies) for collection, retention and refresh if using the official API; do not use this worksheet to build a long-term unauthorized subscriber history.
