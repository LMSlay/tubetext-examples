# Why a WebVTT caption can scroll away before its end time

When a caption disappears early, first check whether the player is rolling up captions in a region. A timestamp tells you how long the cue is active; it doesn't guarantee that the text remains visible. In the [WebVTT specification](https://www.w3.org/TR/webvtt1/#introduction), a new line can push the oldest line out of a full scrolling region before its cue ends.

Save this fictional sample as `rollup.vtt`:

```vtt
WEBVTT

REGION
id:news
width:75%
lines:2
scroll:up

00:00:00.000 --> 00:00:06.000 region:news
First update

00:00:01.000 --> 00:00:07.000 region:news
Second update

00:00:02.000 --> 00:00:08.000 region:news
Third update
```

At 2 seconds all three cues are still active. Assuming each short cue fits on one line and the player implements WebVTT regions, the two-line box can scroll the first update out as the third arrives, even though its end time is 6 seconds. This is a layout expectation from the spec, not a compatibility claim about your player.

**Check before retranscribing:** Open the original VTT and look for a `REGION` block with a line limit and `scroll:up`, then check whether the affected cues refer to it. Compare the same timestamp in your delivery player and a plain-text/timestamp view. If the text is in the source and only disappears in playback, re-running speech recognition won't preserve the layout. If the source text itself is absent, that's a different issue.

In a local check using FFmpeg 7.1.5, `ffmpeg -i rollup.vtt rollup.srt` preserved all three cue texts and timestamp pairs but dropped the region and scroll directives. Keep the original VTT for layout checks; treat SRT as a separate delivery copy and verify it in the target player. That conversion did not test browser rendering.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents an optional SRT export. It is a timed text output, not a promise to preserve a source player's roll-up layout. TubeText Labs maintains the Actor; no Actor or real video was run for this example.
