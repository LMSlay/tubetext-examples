# Change podcast hosts without transcribing your whole archive again

When you move a podcast to a new RSS host, episode titles and audio URLs can change even though the underlying episode did not. Match the episode first, then decide whether the transcript still matches the audio you will publish or play.

| What changed in the new feed? | What to do |
| --- | --- |
| Same episode GUID, different enclosure URL, matching authorized audio | Keep the same episode record. Reuse the existing transcript for that recording. |
| Same episode GUID, corrected or re-edited audio | Keep the episode record and give the audio a new revision. Check the transcript and timestamps; update only what changed or regenerate for that verified version when needed. |
| New or missing GUID on a familiar title | Flag for review. Match against the old feed and recording before treating the episode as new. Title, duration or season/episode number alone does not establish identity. |
| Confirmed new episode with no matching transcript | If transcription is needed and you have the right to process it, submit only this episode or its supported audio source. |

[Apple’s migration guidance](https://podcasters.apple.com/support/3965-how-to-change-hosting-providers) says an episode GUID should survive even an enclosure URL or title change. That GUID identifies the episode, not the audio revision. A different URL alone does not establish that the audio changed. If authorized copies have the same file hash, they are byte-identical; a different hash can also reflect a re-encode or metadata change. For the audio version delivered to listeners, [spot-check phrases and timing](podcast-transcript-audio-version-timestamps.md) before reusing captions.

## Concrete migration check

In this fictional archive, three items point to new URLs: one matched the old audio, one preserves the GUID but fixes a cut at 14:12, and one has an unfamiliar GUID and the old title. Keep the first transcript, review the corrected recording against its current captions, and quarantine the unfamiliar item until you can match it. There is no basis to retranscribe all three or automatically overwrite a saved subtitle file.

Archive old and new feed mappings and verify the destination player before giving a transcript a new revision. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) accepts supported public podcast sources; the migration comparison is an upstream checklist, not a claim that the Actor performs GUID deduplication. Check its [current pricing](https://apify.com/tubetext/podcast-transcript/pricing) before any new processing. This is an editorial example, not a live migration or Actor run.
