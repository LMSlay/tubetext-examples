# Turn release notes into timed text for a silent demo

Use the release notes to decide **what to explain**. Use the final rendered video to decide **what is visible and when**. A feature can be in the release without appearing in the demo. Speech-to-text cannot recover explanatory text that was never spoken.

## Example: match one cue to one visible change

Suppose the notes for version 2.4 say “CSV export now includes a status column” and “background sync is faster.” The silent demo shows the export table but contains no sync timing. At 00:08 the final video clearly shows a column called **Status**. The cursor leaves the table at 00:12.

| Release note | What the final video shows | Decision |
| --- | --- | --- |
| CSV export now includes Status | Status is legible from 00:08 to 00:12 | Add a timed explanation there. |
| Background sync is faster | No timing or comparison shown | Leave it in the release notes; don't describe it as demonstrated. |

In this fictional example, an author-written cue could look like this:

```srt
1
00:00:08,000 --> 00:00:12,000
The export preview now shows a Status column.
```

This is explanatory text, not transcribed speech. If the cut changes, recheck both timestamps against the new export. Keep the release tag, video filename or revision, cue times, and verification together so the old sidecar doesn't travel with a new cut. Also make the essential visual information available in a [descriptive text alternative](https://www.w3.org/WAI/media/av/description/); do not assume a subtitle track alone serves everyone.

For your own YouTube upload, [YouTube Studio supports adding a file with timing](https://support.google.com/youtube/answer/2734796). Its transcript auto-sync guidance assumes speech in the video. On silent footage, author and verify the times against the final cut instead. Check the track in the player before you reuse it elsewhere.

For an authorized finished clip, [TubeText Video Breakdown](https://apify.com/tubetext/video-breakdown-ai) can supply candidate shot notes to review, not exact cue boundaries or evidence for changes that aren't visible. It does not turn release notes into verified subtitles or publish the video. This example is synthetic; no video upload or Actor run was performed.
