# Check transcript search coverage and hit timestamps

A slow search and an incomplete index are different problems. [PodcastClient issue #559](https://github.com/holgerkrupp/PodcastClient/issues/559) reports slow full-library search including transcripts. The issue does not establish why, and the checklist below is for a separate search workflow, not a fix for PodcastClient.

## Index once, then search

- Use an episode's feed identity and episode GUID, plus a cut or media revision identifier. Keep the original playback URL, transcript language/source and cue start/end. A title alone cannot identify an episode cut.
- Index completed transcript segments once. Update or retire segments when the source revision changes. Do not download audio or request fresh transcription on the search path.
- Return a short excerpt and its time in the exact cut. Offer the timestamp as text if the playback surface does not support direct time links.
- Keep coverage next to results. Distinguish an indexed episode with zero matches from episodes that are missing a transcript, failed import, or were not indexed yet. Do not present partial coverage as a complete-library “no matches.”

## Acceptance fixture

| Episode and cut | Result when searching “recorder” |
| --- | --- |
| Episode A, original cut | Hit at 01:02 |
| Episode A, extended cut | Hit at 01:28; never link this offset into the original cut |
| Episode B, not indexed | Mark missing coverage, not a confirmed no-match |

Also search for an absent phrase in an indexed cut to check the actual no-match state. Assess indexing coverage separately from warm and cold query times. Compare the same corpus, query set and search scope before attributing any speed-up. This is a static four-case fixture, not an app benchmark.

For supported media, [TubeText Video & Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript) provides per-item transcript export and an optional SRT sidecar. It does not supply a full-library search index or change the podcast app. Use only source material you are permitted to process.
