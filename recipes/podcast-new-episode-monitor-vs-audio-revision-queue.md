# Keep podcast audio corrections out of your new-episode queue

A daily RSS transcription job can report no new episodes on the same day a publisher corrected an existing recording. An episode identifier, a media URL, and a verified media revision answer different questions.

[Apple's podcast requirements](https://podcasters.apple.com/support/823-podcast-requirements) call for stable episode GUIDs. [TubeText's public input schema](https://apify.com/tubetext/podcast-transcript/input-schema) describes `onlyNewEpisodes` as tracking transcribed episode links per feed, with failed episodes eligible for retry. Its documented `no_new_episodes` result does not certify that previously delivered audio, transcript or downstream players are unchanged.

## Make the two queues independent

| Observation since the last check | New-release queue | Correction queue |
| --- | --- | --- |
| New episode identity without a usable transcript | Add | — |
| Same identity and verified matching audio | No | Reuse existing matching transcript |
| Same identity, publisher confirms spoken audio changed | No | Check existing transcript against revised recording |
| Same media URL and duration, but no revision evidence | No | Unknown if a correction is suspected; do not certify unchanged |
| Transcript-only correction for the same recording | No | Review and replace the transcript artifact, not the audio |
| Missing feed response or upstream failure | Unknown | Unknown; retain last verified state |

For a known correction, store the original episode identity, the correction notice/source, the current playable recording reference and the transcript revision that passed review. A title, file length, or URL alone cannot establish unchanged spoken content.

## Example: a successful daily run can still leave work

All entries below are fictional. The three previously processed episodes have unchanged GUIDs and a fourth entry is a new release.

| Episode | Last checked | Current evidence | Decision |
| --- | --- | --- | --- |
| 41 | 20 min, transcript A1 | Same verified recording | Reuse A1 |
| 42 | 30 min, transcript B1 | Publisher replaced spoken content, still 30 min | Validate B1 against B2 audio |
| 43 | 12 min, transcript C1 | Publisher corrected spelling only | Validate C2; no new audio transcription needed solely for spelling |
| 44 | Not seen | New release, no matching publisher text | New-episode candidate |

There is one new-release candidate, two correction checks and one reusable prior transcript. If the new-release queue empties after episode 44, the two correction checks are still open until verified. If the publisher already supplied a matching corrected B2 transcript, reuse it with permission. Otherwise, submit only the verified target audio or supported specific episode, with the new-only restriction off for that targeted run if appropriate. Review [actual billing events](https://apify.com/tubetext/podcast-transcript/pricing) before starting; a no-new row is not a promise of zero total run fees.

Do not change a show's GUID merely to force reprocessing. Check distribution separately: [Apple's transcript guidance](https://podcasters.apple.com/support/5316-transcripts-on-apple-podcasts) describes providing corrected transcript files through the feed; [YouTube's RSS ingestion guidance](https://support.google.com/youtube/answer/13973017?hl=en) gives a separate re-upload action for changed audio. Neither platform's refresh proves your own saved transcript matches the recording.

A version-aware correction queue is an example for your own workflow, not a TubeText feature or tested schedule. No audio, account, private episode, Actor run or automatic update was used here.
