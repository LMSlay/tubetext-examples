# Keep WebVTT word highlights separate from cue timing

If a transcript export opens in the right place but its words no longer highlight in sequence, inspect the text inside the cue before transcribing the video again. WebVTT can mark points inside one cue with inline timestamps. Those timestamps are on the video timeline, not offsets from the cue start.

## A five-second example

```vtt
WEBVTT

00:00:10.000 --> 00:00:15.000
Make <00:00:11.750>the <00:00:13.000>cut
```

The whole cue starts at 10 seconds and ends at 15 seconds. The in-cue markers put “the” at 11.750 and “cut” at 13.000. They are not additional cues, and the end of the cue does not prove when the final word stopped being spoken. Whether the words are visibly styled as they become active depends on the player and styling.

The [WebVTT format specification](https://www.w3.org/TR/webvtt1/#webvtt-cue-timestamp) requires the inline times to be strictly after the cue start, strictly before the cue end, and increasing within the cue. A marker at 1.750, at exactly 15.000, or before an earlier marker fails that check.

## Pick the export that matches the job

- **Reading or full-line subtitles:** A plain-text copy contains “Make the cut.” A single SRT cue can keep 10.000–15.000 and the same words. This conversion drops the inline timing. Keep the original VTT if you may need the highlighting later.
- **Clicking a transcript to jump to a cue:** Use 10.000 for this cue. Do not replace its start with the first inline marker.
- **Preserving the existing in-cue timings:** Keep the original VTT or store the markers separately. If a clip starts at 8.000 and retains the whole cue, subtract 8.000 from both cue bounds and both markers. The new cue is 2.000–7.000, with markers at 3.750 and 5.000. Preview at the target player before judging the visual result.

This is a synthetic format check, not a TubeText run or evidence of word-level timing from a particular provider. If you start from a [TubeText YouTube transcript](https://apify.com/tubetext/youtube-transcript-fast), inspect the file you actually received before promising inline timing. Do not infer it from the presence of a VTT extension or a cue start time.
