# Re-export corrected transcript text without transcribing again

If the audio is unchanged and the cue boundaries are already correct, fix the saved timed transcript and regenerate the subtitle files. A second transcription can reintroduce the same bad spelling. Keep the original transcript and exports so you can compare or revert.

## Example: fix one name, leave the times alone

This is a synthetic, cue-level JSON shape, not a TubeText or player import schema. In cue `a`, change “Mia Lee” to “Maya Lee.” Do not change either edge, renumber the source IDs or edit cue `b`.

```json
[
  {
    "id": "a",
    "startMs": 1200,
    "endMs": 3100,
    "text": "Welcome, Maya Lee."
  },
  {
    "id": "b",
    "startMs": 3500,
    "endMs": 5200,
    "text": "Let's start."
  }
]
```

Expected SRT (comma before milliseconds):

```srt
1
00:00:01,200 --> 00:00:03,100
Welcome, Maya Lee.

2
00:00:03,500 --> 00:00:05,200
Let's start.
```

Expected WebVTT (period before milliseconds, with the file header):

```vtt
WEBVTT

00:00:01.200 --> 00:00:03.100
Welcome, Maya Lee.

00:00:03.500 --> 00:00:05.200
Let's start.
```

## Before replacing delivery files

1. Render the untouched JSON first. Compare cue count, order, text and start/end times with the approved baseline; allow only deliberate format differences.
2. Render the correction to new files. For each stable source cue ID, compare start and end before and after. Verify the corrected cue is the only text change and untouched cues still match. If one output has no cue IDs, compare ordered cues to the source mapping.
3. If this is only a speaker display-name correction, keep the speaker ID and update the display mapping where supported. Verify what the actual destination shows: plain SRT text does not guarantee structured speaker metadata.
4. Check the edited cue in the actual destination player before delivering. If audio, cue boundaries, or word-level alignment need repair, stop and review that separately. New text does not automatically acquire reliable word timings.

A public [transcript batch request](https://github.com/stefanwebb/named-pipes/issues/43) distinguishes rendering edited timed text from aligning a known script. The sample above is a standalone post-export check, not that project's proposed command, a native Premiere workflow, or a test of a live player. TubeText can provide initial timed exports for supported sources; use the format that your downstream renderer actually accepts.
