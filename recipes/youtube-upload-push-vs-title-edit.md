# A YouTube upload notification arrived: is it actually a new video?

I maintain TubeText. The IDs and events here are synthetic. No webhook, automation, or Actor was run for this example.

[YouTube's push notification guide](https://developers.google.com/youtube/data/guides/push_notifications) says the same subscription can notify you about uploads, title changes, and description changes. An Atom callback is a reason to check the video, not a reason to pay to transcribe it again.

1. Extract `yt:videoId` from each entry. Keep `yt:channelId`, the title, and published/updated values for context. Don't use the title or the most recent `updated` timestamp as the processing key. The original title can be edited; the ID stays useful.
2. Keep an existing-video baseline for the channel and one job record per video for your chosen transcript settings. Before sending a new job, reserve that key atomically so two workers can't both queue it. A known completed key normally gets a metadata update only. If a job failed, use an explicit, bounded retry policy instead of treating a later title edit as an upload.
3. An unknown ID means **unseen by this workflow**, not necessarily newly uploaded. Check the intended channel, publication window and public availability before processing. If your actual goal is to backfill, keep it separate from new-upload monitoring.
4. Caption updates are a different job. Google doesn't list caption changes among the events in this guide. Don't treat the absence of a callback as proof that existing subtitle text hasn't changed.

| Callback in this synthetic queue | Existing state | Expected action |
| --- | --- | --- |
| ID A, description corrected today | A already complete | Update metadata, no transcription |
| ID B, recently published | B unseen and passes eligibility | Reserve once, then queue |
| ID B again | B already queued | Don't start a second job |
| ID C, old publication date, updated now | C unseen | Keep out of the new-upload batch; consider separately for backfill |

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) accepts supported YouTube video links. Feed it only the videos your own workflow accepted; it doesn't turn every notification into a confirmed new publication. Check [current pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) before paid reruns. For playlist-specific behavior, see [video ID vs playlist position](youtube-playlist-reorder-vs-new-video.md).
