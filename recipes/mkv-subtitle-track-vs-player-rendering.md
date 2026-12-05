# An MKV subtitle track is listed, but nothing appears

If the same embedded track plays in one app but not another, start with playback, not a new transcript. The test must use the same file, subtitle track, and moment.

1. **Match the track.** Matroska can contain several subtitle streams. Its [subtitle specification](https://www.matroska.org/technical/subtitles.html) describes how SubRip text is stored as `S_TEXT/UTF8`. An independent inventory, such as [ffprobe](https://ffmpeg.org/ffprobe.html), can identify subtitle streams and language tags. A stream entry is not proof that a cue is active at the playhead.
2. **Match the cue.** Pause at a time when a known line is visible in a reference player. In the other player, select the same embedded language and check that subtitles are enabled. Make sure the reference player did not silently load a different, adjacent SRT file.
3. **Narrow the failure.** If the target player has a separate “open subtitle file” feature, try a verified SRT containing the same line at the same time. If the sidecar works but the embedded track does not, you've narrowed the problem to the embedded playback path; you have not identified the exact cause.

**Fictional check:** At 00:42, the English embedded track reads “Open settings” in Player A. In Player B that same track is selected but the screen stays blank. The matching external SRT does display at 00:42 in Player B. Report the app versions, selected track, timestamp, and these results rather than ordering another transcription.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) documents optional SRT for supported podcast inputs when you need to create a new subtitle file. It does not repair MKV playback or recover an existing embedded track. The example above is illustrative, not an Actor or player test.
