# Check which WebVTT timestamps survive an SRT export

If the words and subtitle blocks survived but the highlight no longer follows the speech, check the source cue before ordering another transcript. A block's start and end time control the cue interval. A [WebVTT timestamp tag](https://www.w3.org/TR/webvtt1/#webvtt-timestamp-tag) inside the text marks a separate timing point. These tags increase in time and must be strictly inside the cue interval. Plain [SubRip](https://www.loc.gov/preservation/digital/formats/fdd/fdd000569.shtml) uses timing at the block level.

## Test a single cue

Save this synthetic example as `source.vtt`:

```vtt
WEBVTT

00:00:01.000 --> 00:00:04.000
Open <00:00:02.000>your <00:00:03.000>notes.
```

Make a separate reading copy with `ffmpeg -i source.vtt delivery.srt`. With FFmpeg 7.1.5, the result was:

```srt
1
00:00:01,000 --> 00:00:04,000
Open your notes.
```

The sentence still spans 1–4 seconds, but the SRT no longer records the two boundaries at 2 and 3 seconds. Comparing cue count, outer times, or text alone would miss that loss. Before handing off:

1. **If the destination only needs readable captions**, send the separate SRT copy. Keep the original VTT untouched.
2. **If the destination needs highlighting or beat-by-beat editing**, keep the tagged VTT or export explicitly timed segments from the original. Check at least one boundary in the destination player; VTT support alone does not establish that the player styles the timed text as intended.
3. **If you only have the SRT**, you cannot recover the original internal timings from it. Retrieve the original track or align a new copy against the authorized media; don't derive word times from equal spacing inside a subtitle.

For an [authorized public YouTube transcript export](https://apify.com/tubetext/youtube-transcript-fast), inspect the timing fields actually delivered before promising word-level synchronization. The conversion above uses a fictional cue, not an Actor output or a player compatibility test.
