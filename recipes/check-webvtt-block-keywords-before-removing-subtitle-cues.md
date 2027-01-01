# Check WebVTT block keywords before removing subtitle cues

When an editor imports a WebVTT file but some cues vanish, compare the source blocks and the imported cue count before ordering another transcription. A prefix such as `NOTEBOOK` is not the same thing as a comment header. Likewise, ordinary cue IDs can begin with `STYLE` or `REGION`.

## Small invented fixture

Save this as UTF-8. It contains one style definition, one region definition, two comments and five timed cues.

```vtt
WEBVTT

STYLE
::cue { color: white; }

REGION
id:lower
width:80%

NOTE Check the microphone.

NOTEBOOK
00:01.000 --> 00:02.000
First observation.

STYLE-1
00:02.000 --> 00:03.000
Second observation.

REGION-1
00:03.000 --> 00:04.000 region:lower
Third observation.

note
00:04.000 --> 00:05.000
Fourth observation.

00:05.000 --> 00:06.000
NOTE this measurement.
STYLE is a word here.

NOTE
Review completed.
```

The following accounting is expected for this well-formed fixture:

| Block first line | Role | Include in spoken-text copy? |
|---|---|---|
| STYLE | style definition | no |
| REGION | region definition | no |
| NOTE Check the microphone. | editorial comment | no |
| NOTEBOOK | cue identifier | yes, payload only |
| STYLE-1 | cue identifier | yes, payload only |
| REGION-1 | cue identifier | yes, payload only |
| note | cue identifier | yes, payload only |
| 00:05.000 … | timing line | yes, both payload lines |
| NOTE | editorial comment | no |

An illustrative case-insensitive starts-with filter for NOTE, STYLE and REGION applied to block headers would wrongly discard four timed cues. A separate line-wise prefix filter would also remove two visible payload lines from the last cue.

## Import checklist

- Keep the original file. Inspect complete blank-line-delimited blocks, not independent strings.
- Identify a cue from a valid timing line at its first or second line. In the second case, the first line is its identifier. Preserve the cue payload and timing separately from that identifier.
- Non-cue comments begin with the uppercase NOTE marker alone or followed by whitespace. The uppercase STYLE and REGION definition headers belong before timed cues. Keep definitions and comments in the original WebVTT; do not mistake them for spoken text.
- Compare five timed cues, six payload lines and cue start/end times before and after conversion. Keep layout settings and editorial notes separately if needed.
- Use a conforming WebVTT parser and validate malformed input instead of treating this table as a general parser. Error recovery and style/region support differ across editors. Test actual playback in the destination app.

For an independent text or SubRip comparison from a video you are authorized to process, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents transcript text, timestamped segments and optional SRT. It is not a WebVTT round-trip editor; these outputs do not establish that the original identifiers, layout or editorial notes were retained. Inspect your existing file first to avoid unnecessary re-transcription.

Reference: [W3C WebVTT, file syntax and parser](https://www.w3.org/TR/webvtt/), sections 4.1 and 6.1.

Static fixture accounting only; no media playback, paid Actor run or claim of editor compatibility.
