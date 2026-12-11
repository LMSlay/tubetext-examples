# Check numeric-only captions after an SRT import

If a caption such as `007` disappears after importing an SRT file, check the original before retranscribing. An SRT block conventionally has a sequence index, a time range, and then caption text. A line of digits after that time range is not another sequence index. See the [Library of Congress SRT format description](https://www.loc.gov/preservation/digital/formats/fdd/fdd000569.shtml).

A [reported import bug](https://github.com/octrow/whisper-gpu/issues/16) dropped numeric-only caption text; its [fix](https://github.com/octrow/whisper-gpu/pull/17) distinguishes the text from the cue number. This is a general import check, not a known issue in TubeText.

## Copy this synthetic fixture into a test .srt file

```srt
1
00:00:01,000 --> 00:00:02,000
Enter the code.

2
00:00:02,500 --> 00:00:03,500
007

3
00:00:04,000 --> 00:00:06,000
Room
42
```

After import, expect three cues, with the same start and end times. Cue 2 must display `007`, not `7` or a blank. Cue 3 must retain `42` as the second caption line. If the target deliberately reflows lines, check that the words and numbers remain and that they stay within the original cue range. Cue 1 is an ordinary control.

- **Original correct, import wrong:** Keep the original SRT and report or fix the importer. Retrying transcription will not repair this behavior.
- **Original already wrong:** Compare with authorized source audio or the reference script before deciding whether to correct the file or regenerate captions. Don't assume the importer caused it.
- **Only the preview looks wrong:** Inspect the actual player output or export before concluding that any cue was lost.

If you're starting with captions from the [TubeText YouTube Transcript Actor](https://apify.com/tubetext/youtube-transcript-fast), compare the original export before handing it to another editor or spreadsheet. These are static checks; no paid run or third-party editor was tested for this guide.
