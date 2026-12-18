# Check the word-timing JSON before rerunning caption alignment

An aligner can report an empty word file even when the JSON is full of timings. First check where the producer put those timings and what shape the consumer expects. If you already have usable word boundaries, another transcription run won't fix the handoff.

## Inspect the input and the output separately

[Hyperframes' changelog-video issue](https://github.com/heygen-com/hyperframes/issues/10413) reports three mismatches at a specific revision. The [aligner at that revision](https://github.com/heygen-com/hyperframes/blob/cbd684ee73f2d182aa18659bffe5d449bb2e3b33/.claude/skills/changelog-video/scripts/align-captions.mjs#L33-L37) expects an input array, not an object with a `words` property. A fallback that writes Whisper-style segments can have actual words at `segments[].words[]`, with the token under `word` rather than `text`.

| Sample | What to hand off |
| --- | --- |
| `[{"text":"Hello","start":0,"end":0.4}]` | The array itself at the aligner input |
| `{"segments":[{"words":[{"word":"Hello","start":0,"end":0.4}]}]}` | Flatten the word arrays in source order and rename `word` to `text` |
| `{"segments":[{"text":"Hello world","start":0,"end":1}]}` | Segment timings only. Don't invent boundaries for the two words. |
| `{"lines":[...]}` | If the [renderer expects the lines array](https://github.com/heygen-com/hyperframes/blob/cbd684ee73f2d182aa18659bffe5d449bb2e3b33/.claude/skills/changelog-video/examples/master-skeleton.html#L110-L115), pass `lines`, not the file's outer object. |

Keep the original JSON. For a conversion, check the word count across both forms, confirm the first and last tokens and timestamps, and reject blank tokens, non-numeric or missing times, and end times before start times. A start at zero is valid. For a missing or partial word track, keep the segment transcript and surface the missing detail instead of silently falling back to estimated timings.

Fixtures above are synthetic. Check the input contract for your installed revision. [TubeText's YouTube transcript schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) is useful for checking source text and the timings present in your own result. It isn't a drop-in exporter for this renderer or proof of word-level alignment.
