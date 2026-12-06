# Check podcast discovery filters before paying to transcribe

If your topic monitor missed a known episode, determine whether it was ever eligible for transcription. Generating transcripts for the currently selected list won't restore episodes dropped by a title match or a duration gate.

## Compare two runs on the same feed snapshot

1. Export the available items from the trusted public RSS feed: show/feed identifier, episode GUID, title, description, publication date and episode link. Hold the snapshot and date range fixed. A directory may find the show; it does not prove it indexed every episode.
2. Normalize a reported duration to seconds. Keep its origin (publisher field or verified media metadata). Leave absent or malformed durations unknown. An enclosure's byte length is not a duration. Mark trailers and bonus items separately if your intended selection excludes them.
3. On the same input, compare strict keyword + duration rules against a metadata-first pass: use an explicit synonym list, match title or description, and hold unknown-duration matches for review instead of silently dropping them. Change one rule at a time if you need to diagnose the reason.
4. Spot-check known positives and negatives before the transcript stage. Report which relevant items reappeared, which unrelated items appeared, and how many candidates remain unknown. This is recall within your verified sample, not coverage of all podcast apps.

## Static comparison

Topic: urban heat. Strict baseline: exact phrase in title and a 15-minute floor. Alternative: title or description using an explicit synonym list; review 5–120-minute candidates with unknown duration handled separately.

| Episode (invented) | Duration | What changes? |
|---|---:|---|
| Cool roofs in dense cities; notes mention the heat-island effect | 9 min | Missed by both strict rules; eligible for metadata review |
| Urban heat and nighttime temperatures | 28 min | Selected under both approaches |
| Heat islands and street trees | Unknown | Review duration and match; don't assume zero minutes |
| Hot summer playlists | 44 min | Rejected: no relevant topic evidence |

If the title/notes already answer your selection question, there is no need to transcribe. If you need to find what was actually said, first check authorized publisher transcript availability. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) accepts exact Apple Podcasts episode links or direct authorized audio. Provide selected episodes individually instead of passing the entire feed and assuming it will apply your custom discovery rules. Check [current pricing](https://apify.com/tubetext/podcast-transcript/pricing) before running. [Apple's RSS requirements](https://podcasters.apple.com/support/823-podcast-requirements) explain episode identity and enclosure metadata. No feed or Actor run was performed for this synthetic comparison.
