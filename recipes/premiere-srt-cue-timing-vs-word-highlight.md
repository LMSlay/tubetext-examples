# Import editable captions into Premiere without inventing word timing

Start with SRT if you need one editable caption block per cue. If you need each word to light up when spoken, first check whether your source actually contains word timestamps.

[Adobe documents](https://helpx.adobe.com/ie/premiere/desktop/add-text-images/insert-captions/import-caption-file-from-third-party-service.html) importing an SRT as project media and dragging it into a sequence to create a caption track. The [Library of Congress format description](https://www.loc.gov/preservation/digital/formats/fdd/fdd000569.shtml) describes the numbered SRT blocks and their start/end timestamps. A plain block like this does not locate either individual word:

```srt
1
00:00:02,400 --> 00:00:04,000
Wait here.
```

If the subtitle file is clip-relative and its zero is placed at sequence time 10 seconds, the cue should appear from 12.400 to 14.000. Check the first and last cue in the actual sequence; do not both add the offset to the file and place the file at the same nonzero point. For an already sequence-relative file, place it against the matching sequence reference instead.

## Choose what to preserve

| Available timing | Safe output |
| --- | --- |
| Exact cue start/end; no word timestamps | One editable cue with the original span. For emphasis, style the whole cue or label the word timing as unknown. |
| Real word timestamps from the same audio edit | Keep them in a separate word-timing source. Verify the editor/template actually uses that data; importing plain SRT does not automatically create word animation. |
| Word timestamps missing for some words | Keep the complete cue. Mark the word track incomplete rather than treating evenly divided time as measured speech. |
| Word timestamps refer to an earlier audio cut | Realign them to the current cut before using word highlights. |

This is a static example, not an Adobe playback test or an animation tool. For an authorized public YouTube video, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) documents the optional `includeSrt` input and `srt` output. That provides an importable subtitle representation when available, not a guarantee of word alignment, styled graphics, or editable word animation. Check pricing before running.
