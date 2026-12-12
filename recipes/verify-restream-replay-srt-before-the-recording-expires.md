# Verify a Restream replay SRT before the recording expires

Restream's [paid-plan transcript export](https://support.restream.io/en/articles/11750949-transcribe-your-restream-recordings-and-uploads) gives you TXT with optional timestamps. Keep it for notes and quotes. If your editor asks for timed subtitles with start and end times, get a real SRT or WebVTT file. Renaming the TXT doesn't convert it. Restream's [SRT streaming protocol](https://support.restream.io/en/articles/9943983-how-to-stream-to-restream-using-srt) is unrelated to the subtitle file format.

## Save the exact replay cut, not just a link

1. Pick the final recording or trimmed upload that you will actually publish. Record its identity, duration and revision. Save an authorized copy while you have access; the [recording window](https://support.restream.io/en/articles/4379939-download-your-recordings) depends on the plan. A share link is not an offline backup and might require a passcode or block downloading.
2. Check [what was trimmed](https://support.restream.io/en/articles/8370589-trim-and-cut-your-videos). Trimming a Recording creates a separate item in Uploads. If the original was itself an Upload, deleting it also removes its derivatives. Don't delete the source until you've verified the actual files you need are safely retained.
3. Look for an existing approved subtitle file for the exact cut and locale. Reuse it only after reading the file and reviewing playback. If you have a valid subtitle file for the uncut recording, recheck the mapping before transferring any times; a single offset can't fix cuts in the middle.
4. If the verified subtitle is missing and your organization authorizes cloud processing, consider a draft from an approved accessible final media file. In [TubeText Any Video Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript/input-schema), opt into `includeSrt` or `includeVtt` as appropriate. Don't change the recording's visibility or share the passcode to make an input work.

## Verify delivery while you still have playback

- Confirm that the file contains nonempty cues, valid start/end times, the actual requested locale and the correct cut. Check that its last cue doesn't exceed the replay duration.
- Compare early, middle and late speech against the final playback. If a check fails, mark it for review rather than automatically ordering another transcript.
- Keep the approved media and subtitle versions together. Check your permissions before sharing either file. If no source copy remains and the replay is no longer available to you, record it as unavailable; an expired link cannot supply audio.

**Fictional example:** An original recording is 58 minutes and the uploaded recap is 22 minutes. The recording's native TXT helps find quotes. The recap needs its own checked SRT. Renaming the TXT or trimming every cue after minute 22 will not align the recap after internal edits.

This example has not downloaded, transcribed or uploaded any recording. It does not cover live caption transport.
