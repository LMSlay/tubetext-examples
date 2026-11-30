# Keep the platform sound label separate from the audio in a video brief

If an editor is collecting references from public short videos, record **what the platform calls the sound** separately from **what you hear at the moment you want to reference**. For example, a clip titled “Original sound” can still have music underneath a spoken hook. That label does not identify the song.

[Tubetext Video Breakdown's documentation](https://apify.com/tubetext/video-breakdown-ai#accuracy-honestly) says song names come from the platform's sound information, not recognition by ear. Where audio was analyzed, the breakdown can describe voice, music and effects. Some paths are limited: the documented fast mode for longer captioned YouTube videos does not send the audio track to the analysis.

## Record three separate fields

| What to record | Example for a synthetic reference |
| --- | --- |
| Platform sound label | Original sound |
| Cue checked in the original video | 00:03–00:05: voice starts over a drum beat |
| Track identity | Unknown |

1. Keep the original URL and timestamp range in the brief. If a description matters to an edit, play that range back and mark whether someone confirmed it. If the source is unavailable, leave the cue unverified.
2. Keep speech and lyrics separate. The Actor's README describes `hasSpeech: false` for music-only audio and a separate `lyrics` field when lyrics were picked up. Do not count lyrics as script or a spoken CTA. Check on-screen text separately; a silent or music-only video can still show the offer.
3. For a new edit, translate the reference into a cue you can reproduce independently, such as “start narration two beats after the music.” Verify the actual source and permissions separately before reusing any recording.

Use a saved breakdown if you have one. A second analysis does not turn a platform label into a track ID. This is a static review example; no video or Actor was run.
