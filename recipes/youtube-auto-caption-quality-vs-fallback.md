# Why turning on AI fallback doesn't replace bad YouTube captions

“Transcript ready” can mean text was delivered, not that someone checked the words against the recording. An available caption track can miss a quiet answer while still returning a successful result.

1. **Confirm what arrived.** In [TubeText YouTube Transcript Fast's output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema), `status` describes the result and `source` distinguishes the caption path from Whisper AI. The documented caption source label alone does not identify creator-edited versus automatic text. Check the actual track when provenance matters.
2. **Check one disputed moment before rerunning.** Listen at the timestamp in the authorized playback and compare the line with the native caption and your export. [YouTube's caption guidance](https://support.google.com/youtube/answer/6373554?hl=en) warns that background noise and other audio conditions can affect accuracy. If the export repeats the native error, another retrieval of the same track isn't a correction. If they differ, verify the language, track and recording edit before changing anything.
3. **Choose an explicit repair path.** The [Actor input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents `aiFallback` for videos with no captions, not as a force-retranscribe setting for an existing low-quality track. `preferManualCaptions` prefers a creator track when both exist; it doesn't create one. For a local edit, correct the known line against the audio, use an authorized corrected track, or compare a separate transcription of authorized audio. Keep the initial export and the repair separate. If you can't tell what was said, leave it unresolved.

**Fictional check:** At 05:24 the recording contains a softly spoken “not this week,” but the captions omit “not.” If both export and native track have the same omission, do not mark the entire video as verified, change the quote's meaning, or assume another identical run fixes it.

No live video, Actor run, speaker labeling, or transcription accuracy benchmark was exercised for this example.
