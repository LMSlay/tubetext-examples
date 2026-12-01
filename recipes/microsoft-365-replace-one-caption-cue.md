# Fix one wrong caption in a Microsoft 365 video without transcribing it again

If the video and its existing transcript are in sync but one product name is wrong, correct the text in that cue. First verify the word against the audio; do not infer it from a slide title or regenerate a whole track to fix one spelling.

[Microsoft's instructions](https://support.microsoft.com/en-us/clipchamp/stream-pages/view-edit-and-manage-video-transcripts-and-captions) describe in-player transcript editing on eligible videos and downloading an existing track as WebVTT when you have edit permissions. To use the file workflow, keep the original, edit a copy, then choose **Video settings → Transcripts and captions → … → Replace** on the intended track. If you only have viewing access, ask the owner to correct it; a missing edit control is not evidence that captions are absent.

## Worked example: fictional video and cue

The narrator says “Render Meter” at 00:42. The English cue already points to the right audio:

```vtt
WEBVTT

00:00:42.000 --> 00:00:44.500
Open Render Matter before running the export.
```

In the replacement copy, change only `Render Matter` to `Render Meter`. After replacement, select the English track as a viewer, seek to 00:42, and verify the corrected caption and the two neighboring cues. Avoid changing the timestamps, touching the other language track, or assuming the updated term appears in Microsoft 365 search immediately. If the cue is late across the video, check whether you have the right video version before editing words or applying a blanket shift.

Keep personal or confidential recordings within your approved workspace. For a supported **public** source you have rights to use, the [TubeText Podcast & Video Transcript Actor](https://apify.com/tubetext/any-video-podcast-transcript) is a separate extraction workflow, not a Microsoft 365 connector or permission workaround. No Actor, Microsoft tenant, or private recording was used in this example.
