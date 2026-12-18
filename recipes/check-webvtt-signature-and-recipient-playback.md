# Check the WebVTT signature in the downloaded subtitle

A file can be called `demo.vtt` and still contain something other than WebVTT. Inspect the received file itself before re-running speech recognition or changing cue times.

[Zip Captions #166](https://github.com/jptrsn/zip-captions/issues/166) reports finding an export code path that puts the transcript title where the WebVTT signature should be. The examples below are synthetic, not a Zip Captions run or fix.

## Compare with a known cue

Save this as UTF-8 and load it with a short authorized video:

```vtt
WEBVTT

00:00:02.000 --> 00:00:04.000
Caption delivery check.
```

[The WebVTT format](https://www.w3.org/TR/webvtt1/) allows an initial UTF-8 byte-order mark before `WEBVTT`, and optional header text on the signature line. This example uses a clean empty line to separate the header from the cue.

| What the actual download contains | What that establishes |
| --- | --- |
| `WEBVTT`, a blank line and the known cue | Expected structure for this fixture; verify the cue plays. |
| `Project demo` followed by otherwise plausible cues | Title replaced the signature; the file isn't valid WebVTT as delivered. |
| An SRT renamed to `.vtt`, with comma milliseconds | The name doesn't convert the format. Export WebVTT instead of renaming. |
| Correct signature but no cues | A header alone is not subtitle coverage. Check whether the export should have contained speech. |

1. Open the downloaded file, not the title field in the application. Compare the signature, blank separator, and a cue against the expected text and timing. Don't just add a signature to an arbitrary transcript: the actual cues must also follow the WebVTT syntax.
2. Load the same file in the receiving player's normal caption workflow. At 00:03, verify that the expected cue appears and that old or automatically loaded tracks are not masking a failure. If the file works locally but not when hosted, inspect the response reaching the player separately from the downloaded file, including whether it serves actual captions rather than an HTML error page and whether the player expects `text/vtt`.
3. Keep the approved text and timing when the problem is the export wrapper. Save a corrected version separately and check both bytes and playback before replacing any approved file.

TubeText can provide source caption text and timing for a test. This checklist does not establish any specific recipient's behavior or claim an exporter fix.
