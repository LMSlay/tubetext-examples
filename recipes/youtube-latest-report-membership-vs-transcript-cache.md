# Refresh the latest YouTube video report without rerunning every transcript

A saved transcript tells you what text you already have. It does not tell you which videos belong in this week's “latest uploads” report. Keep the **dated video list** separate from the transcript cache, and join by video ID before rendering. If the report is deliberately pinned to a historical set, use that set instead of silently refreshing it.

[YouTube's uploads playlist guide](https://developers.google.com/youtube/data/guides/implementation/videos) explains how to enumerate a channel's uploads. The [playlist item reference](https://developers.google.com/youtube/data/reference/rest/v3/playlistItems) distinguishes when a video was published from when an item was added to a playlist. Pick one report policy: for example, latest public uploads by video publication time, or the playlist's current order. Those are not interchangeable.

## Worked example: the latest three

| Snapshot | IDs in display order | What the report should show |
| --- | --- | --- |
| Monday | C, B, A | C and A have usable text. B is pending. |
| Tuesday | D, C, B | Reuse C. Fetch D; check B only if its retry is due and eligible. A leaves the report but remains in storage. |

If D succeeds and B still has no usable track, Tuesday has **2 of 3** covered. If you instead take the three newest successful jobs from the cache, you might include A to hide the gap. Do not use “latest processed” as a substitute for “latest published.”

1. Capture the current membership and ordering once per report, with channel identity, capture time and source scope. Keep rows with a known missing transcript and show a sensible status. If discovery failed, call an old report an old snapshot rather than silently rebuilding from it.
2. Reuse text only for the same video, language and applicable track/version. A cached failure is not a permanent decision; record why and when it can be retried. Don't treat an unreturned row as proof a video has no captions.
3. Save the old snapshot for comparisons. If an overview uses only covered videos, state that denominator and compare matching groups before calling a change a trend.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents direct video inputs and a separate per-source video cap and “Only new videos” option. A new-video result set is not the full report manifest; keep your own membership list. To avoid rerunning the batch, give the Actor only authorized candidate URLs requiring new work. Check [pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) for charges before execution.

The two snapshots are fictional and their membership/coverage were checked offline. No YouTube or Apify job was run.
