# Check a missing WebVTT cue before re-transcribing

If a caption is in the `.vtt` file but disappears after import, compare two working copies before paying to transcribe again. The [WebVTT format](https://www.w3.org/TR/webvtt1/#webvtt-cue-block) allows a space or a tab between the end timestamp and optional settings such as `align:start`.

## Make a one-change comparison

Keep the original. In a working copy, change only the separator immediately before `align:start` from a literal tab to a space. Use the same media and import both files into the same app version. This is a synthetic example; it was not exported from an Actor.

```vtt
WEBVTT

keep-this-id
00:00:03.000 --> 00:00:05.000 align:start
La entrada está a la izquierda.
```

The example shows the space version. For the tab version, replace that one space before `align:start` with a literal tab, not the printed characters `\t`. Expect the same cue ID, 3–5 second timing, text and alignment under the format. Don't globally replace tabs inside caption text.

- **Only one copy imports:** save both files and the importer version. Report the difference, rather than assuming the text or timing went missing during transcription.
- **Both files import:** the separator does not explain your original failure. Compare a failing cue from your real track and check its timing, blank-line separation, and any additional settings.
- **Both files fail:** test a separate copy without optional settings. If that works, document that you may lose positioning or alignment in the simplified copy. Keep the original for delivery.

If you're serving the file from a website, [check the actual track response first](webvtt-check-hosted-track-response.md). If the text really is missing from an authorized public YouTube source, compare the original caption track before considering [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-scraper). A new transcript will not fix an importer that drops a valid cue.
