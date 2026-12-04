# Check subtitle placement separately after converting WebVTT to SRT

If captions stay in sync but now cover a speaker label or a number, check cue placement before generating a new transcript. WebVTT puts layout settings such as `line`, `position`, `size`, and `align` after the end timestamp. A plain SRT with the same words and times does not preserve those settings.

Here is a synthetic cue in an authorized local file:

```vtt
WEBVTT

00:00:04.000 --> 00:00:06.500 line:10% position:20% align:start
Check the lower-right total.
```

The plain-text SRT delivery copy might be:

```srt
1
00:00:04,000 --> 00:00:06,500
Check the lower-right total.
```

Both cues cover 4.000–6.500 seconds. Only the source cue sets a line and horizontal position. [The WebVTT specification](https://www.w3.org/TR/webvtt1/#webvtt-cue-settings) defines those settings; the way the text lands also depends on the target renderer, viewport and active captions. The SRT shown here is the intentionally plain form, not a claim about every converter or nonstandard extension.

1. Keep the original VTT untouched. Compare cue text and start/end times before diagnosing a sync or transcription problem.
2. Inspect the original cue's settings and any relevant style or region. Open the result in the actual player or editor at a frame with existing titles or graphics.
3. If positioning matters, retain WebVTT where supported, or place the captions in the destination editor and verify the result. If words and timing are already correct, regenerating speech recognition won't restore the lost layout.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) offers an SRT delivery field for supported public sources you are authorized to process. Treat that as text plus timing, not a restored copy of the creator's authored placement. If you control the source track, [keep an original-format export as well](youtube-caption-download-source-format-vs-converted.md). The examples are synthetic; no converter, video player, or Actor was run.
