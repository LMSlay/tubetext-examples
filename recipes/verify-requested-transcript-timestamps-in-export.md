# Verify timestamps in the export, not only in the request

A transcription job can return the words and still miss the requested timing fields or put the words at the wrong point. Run both checks before handing off a timed transcript.

1. **Confirm the input type.** If the API schema expects a JSON boolean, send `true` or `false` without quotes. A console checkbox and a string such as `"Yes"` are not necessarily equivalent. Check the actual payload and whether the API expects the option at a different level. See [JSON Schema's boolean reference](https://json-schema.org/understanding-json-schema/reference/boolean).
2. **Check the output type and units.** Confirm the requested word- or segment-level fields exist in the final exported item. HTTP acceptance, a successful run, or a nonempty transcript is not enough. A word-level field should not be inferred from segment timestamps.
3. **Spot-check the timeline.** Match a spoken phrase near the start and after a pause. Check the last spoken phrase against the source duration. Use a tolerance appropriate to the player and rate; flag unexplained differences instead of truncating or clamping times silently.
4. **Keep uncertain data separate.** If words are right but timing isn't, retain the text as an untimed result and block a timestamp-dependent handoff until verified.

| Synthetic example | Outcome |
| --- | --- |
| Text present, word timings absent despite request | Untimed text only; check option and export path |
| Phrase at 01:04, exported at 00:18 after a silence gap | Timing failed even though fields exist |
| File is 7.05 s, last word ends at 7.26 s | Check units, padding and alignment; do not silently clamp |
| Verified anchor after a pause and end within expected tolerance | Timing passed for the checked anchors |

Examples are synthetic checks, not product benchmarks. Compare the [reported VAD offset](https://github.com/ggml-org/whisper.cpp/issues/4243) and [reported batched end-time mismatch](https://github.com/SYSTRAN/faster-whisper/issues/1753). Before using the [TubeText Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript), check its current input and output formats; this guide does not claim that it exposes a particular word-timestamp option.
