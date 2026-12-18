# Attach imported podcast transcripts to the right episode

A transcript can correctly point to the audio it was made from and still appear as a stray document in an episode library. In [a reported trial of 200 episodes](https://github.com/withmarfa/plugins/issues/656), the library recorded source lineage but did not treat each transcript as part of the corresponding episode. Those are two different links.

## Store ownership separately from source audio

- **Episode ownership:** Attach the transcript and subtitle file to your verified episode ID. Use a feed identifier plus a verified episode GUID to resolve the record if needed. Treat a title match as a review hint, not a key. Hold rows with missing or ambiguous matches.
- **Audio lineage:** Also preserve the audio URL or revision that generated the text, if you know it. This helps when audio changes and timestamps no longer line up. It should not be the sole link that keeps the transcript visible.
- **Retry safely:** Use a stable transcript ID for retries or backfills. Keep different revisions or languages distinct. Re-running the attachment step should not add a second copy, untrash an item, or cause a second transcription.

## Test recycle-bin behavior before a bulk import

These are example expectations for a **soft-delete** policy, not instructions to permanently delete records. Check your retention policy and test on copies.

| Test | Expected result |
| --- | --- |
| Two shows publish episodes called “Trailer” | Hold any title-only match; don't automatically attach to either. |
| Remove the audio file but leave the episode | Keep the attached transcript; flag its audio as unavailable. |
| Trash the episode, then restore it | Bring back transcripts hidden by that episode action only. |
| Trash one transcript manually, then trash and restore the episode | Keep the manually trashed transcript in the bin. |
| Retry an already applied attachment | No duplicate and no change to trash state. |

Before backfilling old rows, preview counts for **matched**, **ambiguous**, and **unmatched** separately. Inspect a small approved subset, including at least one episode with no remaining audio. Don't regenerate text just to repair its episode link.

[TubeText's Podcast Transcript output](https://apify.com/tubetext/podcast-transcript/output-schema) documents episode and feed URLs that can be empty; retain the episode key from your own ingestion step. The Actor exports transcript data. It does not manage your library's attachment, trash, or restoration policy. The table is synthetic and does not demonstrate a live migration.
