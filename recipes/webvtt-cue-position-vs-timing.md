# Check WebVTT placement separately from timing

A subtitle re-export can keep the start, end and text of a cue while moving it. [The WebVTT specification](https://www.w3.org/TR/webvtt1/) keeps cue-box position and text alignment in settings on the timing line. A correct timestamp doesn't show that those settings survived.

## Fictional before and after

Original cue:

```vtt
WEBVTT

00:00:08.000 --> 00:00:10.000 line:10% position:15% align:start
Check the pressure reading.
```

If the exported timing line is only `00:00:08.000 --> 00:00:10.000`, the wording and time still match, but the original instructions for the caption box and text alignment are gone. The player may render it at its default location, potentially over an on-screen reading. Don't shift the cue in time to solve a placement problem.

Compare text, start/end time and settings separately. If settings are stripped, keep the original VTT available and restore them only to the matching edited cue. If settings are present but the display still differs, preview the same cue in the destination player: rendering and user overrides can affect placement. Keep embedded layout distinct from a plain sidecar created from transcript text.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) supplies text and timed transcript exports; regenerating speech isn't a way to recover the original VTT layout. If the cues really are arriving at the wrong time in HLS, see [the timestamp-map check](hls-webvtt-timestamp-map.md). Static fixture only; no Actor run or player compatibility test.
