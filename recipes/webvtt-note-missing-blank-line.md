# Check the blank line after a WebVTT NOTE before re-transcribing

If a subtitle disappears immediately after adding an editor's note, inspect the exported `.vtt` before generating a new transcript. A WebVTT comment begins with `NOTE` and ends at the next blank line. The `-->` marker belongs to a cue timing line, not a valid comment. A missing blank line can leave the timing line inside the same text block as the note. A tolerant reader might recover; that doesn't make the file valid.

## A one-line repair

Here are two invented cues. The line beginning `00:00:03.000` has no blank separator after the note:

```vtt
WEBVTT

00:00:01.000 --> 00:00:02.000
Open the lid.

NOTE Editor: confirm the label.
00:00:03.000 --> 00:00:04.000
Press Start.
```

Insert one empty line between the note and the second cue:

```vtt
WEBVTT

00:00:01.000 --> 00:00:02.000
Open the lid.

NOTE Editor: confirm the label.

00:00:03.000 --> 00:00:04.000
Press Start.
```

An offline text-block check finds one separate cue block before the change and two after it. The second cue remains 3–4 seconds in both files. That is a structural check, not a browser playback test.

1. Save a copy first. Check for blank lines around the comment and compare the two cue times and texts before and after the edit.
2. Re-import the repaired copy in the same player or editor. If the second cue is still absent, check whether it is present in the file before the note was added or in a separate export. A playable file in one app isn't proof another app will accept it.
3. If you need a separate comparison export for a video you can process, the [TubeText YouTube Transcript Fast input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents `includeSrt`, which adds an `srt` field in SubRip format. It does not repair a WebVTT file or preserve its notes. Don't re-run just to fix a separator.

Source: [W3C WebVTT syntax and parsing](https://www.w3.org/TR/webvtt1/). No Actor or media playback was run for this example.
