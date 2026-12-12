# Resume a podcast transcript archive by episode and audio revision

For a one-time backfill, keep a manifest of the episodes you intend to process. A feed's “latest episodes” list is a moving window, and some feeds omit older episodes entirely. Before paying to transcribe an episode, see whether the publisher already provides an authorized transcript via the [podcast:transcript tag](https://podcasting2.org/docs/podcast-namespace/tags/transcript). Verify language and match it to the actual audio version.

## Keep the identity and the output separate

| Field | What to record |
|---|---|
| Feed | A stable internal feed ID. Map a verified feed redirect to the same ID; don't assume two feeds with the same title are the same. |
| Episode | The feed's [RSS item GUID](https://www.rssboard.org/rss-specification#ltguidgtSubelementOfLtitemgt), kept as an opaque string. If absent or reused, hold the row for review rather than merging by title. |
| Audio revision | A verified revision or content fingerprint of the audio you're allowed to process. A reused enclosure URL is not proof of identical audio; dynamically inserted ads can shift later cues. |
| Language and deliverables | Specify the intended language and which files are required, for example SRT and text. |
| Work record | Exact run ID, status, exact returned item, where the output is retained, and QA status. A launch receipt does not mean the episode is complete. |

One fictional row: `feed-demo / episode-a / audio-v2 / en / SRT / existing-run-012 / verified`.

## Only queue what needs doing

1. Export the desired inventory from your publisher or archive. Compare it with the feed before labeling the archive complete; older episodes may be absent, even when a fetch succeeds.
2. **Skip** only when the exact feed, GUID, audio revision, and requested language already have a retained, validated result. A nonempty subtitle should belong to that recording and contain valid timed cues; spot-check a later phrase and time against the audio.
3. **Wait** if the matching job is queued, running, or its original submission outcome is unknown. Reconcile its exact Run ID before starting another copy. **Hold** rows with ambiguous identity or audio version so you don't deliver wrong subtitles.
4. **Queue** a still-needed episode if no matching job is active and there is no valid retained output. Retry failed items selectively. Superseded revisions aren't valid for a new audio version; keep the old result separately if it has archival value.

For [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema), a whole show defaults to the latest 3, with a configured maximum of 500. The documented feed-specific `onlyNewEpisodes` tracks previously transcribed episode links and retries failures; it is not an audit of audio revisions or preserved outputs. For a controlled backfill, pass supported single-episode links or direct audio URLs from the reconciled manifest, in small batches. Check [live pricing](https://apify.com/tubetext/podcast-transcript/pricing) for processing and applicable start, transcription, and optional charges. No live Actor was run for this guide.
