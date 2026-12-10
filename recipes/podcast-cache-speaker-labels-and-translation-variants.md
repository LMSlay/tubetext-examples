# A cached podcast transcript is not every requested output

If a rerun returns the right episode and the right words but lacks speaker labels or translated notes, check what the cached record actually contains. The episode identifier can match even when the requested outputs differ.

## Check each output separately

| The request needs | What to verify before reuse |
| --- | --- |
| Source-language transcript | The same audio version and language, with the expected timing detail |
| Speaker-labeled transcript | Labels exist in the requested output, and one audible speaker change aligns with a label change |
| Translated notes | The specified target language and the same source transcript revision |

For example, an earlier run saved a Spanish transcript. A later request asks for Spanish text with speaker labels and English notes. Reuse the Spanish words where your pipeline supports it, but only mark the whole request complete after checking the labels and English notes. If labels are missing, generate or request that output and listen at one transition. Do not attach the old language tag to the translated notes or assume the translated text has the original word timings.

A practical cache record stores the source revision and separately records completed outputs. When a runner can't upgrade individual outputs, one fresh controlled run can distinguish a stale cache result from an input or model problem. Do not disable caching across a whole archive to debug a single episode.

This is a static example, not a claim about a specific service's cache implementation. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) offers optional estimated speaker labels from transcript wording. For timing-sensitive or overlapping speech, review the audio; estimated text labels are not equivalent to acoustic diarization.

References: [A public cache reproduction](https://github.com/chipi/podcast_scraper/issues/2775) · [Google Cloud: speaker diarization as an explicit recognition option](https://docs.cloud.google.com/speech-to-text/docs/v1/multiple-voices).
