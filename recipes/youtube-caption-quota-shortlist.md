# Budget YouTube caption requests: shortlist videos before downloading tracks

Decide which videos actually need a transcript before making caption calls. A playlist index or a title/description preview is useful for that decision, but it is not a transcript.

## If you can edit the videos: count the official API calls

Google documents [50 quota units to list a video's caption tracks](https://developers.google.com/youtube/data/reference/rest/v3/captions/list) and [200 units to download one track](https://developers.google.com/youtube/data/reference/rest/v3/captions/download). Both methods require an authorized caption scope, and download also requires permission to edit the video. A public watch page or a Google connection that can read video metadata does not grant that permission.

For 40 videos, listing once and downloading one track per video costs `40 × (50 + 200) = 10,000` units. This uses the entire [default shared daily allocation](https://developers.google.com/youtube/data/determine_quota_cost), before any `videos.list` call, additional tracks, or retries. Separate search and upload limits do not add capacity to the shared bucket. Check the actual project quota, leave room for other endpoints, and remember the daily reset follows Pacific Time. If a stored track ID is still valid and you already know it is the correct track, you need not list again just to find that ID.

## If you are processing authorized public links: separate caption attempts from paid transcription

Suppose an existing catalog lists 100 videos, and you need transcripts for only 10 distinct video IDs. Pass those 10 rather than the entire playlist to the [TubeText YouTube Transcript Actor](https://apify.com/tubetext/youtube-transcript-fast/input-schema).

1. For the first pass set `aiFallback: false` explicitly. The Actor's default is on. Caption-only runs can still incur caption and Actor Start charges; this is not a free-pass setting.
2. Keep the actual output status, language, and source for each ID. Check a failure reason before calling it “no captions”: access, language, duration limits and upstream retrieval failures are different cases. Do not treat title or description as spoken text.
3. Decide separately whether eligible unresolved videos are worth a transcription run. Send only the selected IDs, check the durations and the [pricing event table](https://apify.com/tubetext/youtube-transcript-fast/pricing), and include the second Actor Start if billed. Record how many transcripts were delivered, not just how many videos were requested.

The 100-to-10 example is synthetic. It cuts 90 inputs from the caption queue, not necessarily 90 billable results. Google quota units and Apify charges are separate, and no video, API or Actor was tested here.
