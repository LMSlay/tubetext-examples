# Measure final transcript latency without turning timeouts into zeroes

A streaming recognizer that stops sending text may be done, disconnected, or still holding a partial result. If the final never arrives, recording latency as zero rewards the system that dropped the most work.

1. For each planned fixture, give the turn a stable ID. Record a monotonic timestamp at the same boundary (for example, when the last audio sample was handed to the transport), and a second timestamp when the consumer accepts the final transcript that satisfies the test. For multi-segment turns, a provider-final segment is not necessarily the end of the whole turn. For example, [Cloud Speech-to-Text defines `isFinal` for a portion of the audio](https://docs.cloud.google.com/speech-to-text/docs/reference/rest/v2/StreamingRecognitionResult); `resultEndOffset` is an audio offset, not when the response arrived.
2. Give each turn the same documented deadline. Include partial-only, timeout, rejected, and disconnected as separate outcomes. An abandoned partial doesn't count as final even when it has words. Preserve completed results, and mark a verification gate failed if it required all turns to finish and any did not.
3. Report **completed / planned** and the **conditional median of completed turns** separately, with the raw count behind that median. Keep missing latencies absent, not zero; a run with no accepted finals has no completed-turn median. When comparing engines, use identical authorized fixtures, input pace, and configuration. Report completion along with any speed comparison. An end-of-audio timer cannot be compared to one that starts when a user begins speaking.

| Fictional benchmark: same four turns, same deadline | Accepted final latency | Completion | Median of completed turns |
| --- | --- | ---: | ---: |
| A | 200, 400, timeout, partial-only | 2/4 | 300 ms |
| B | 350, 450, 550, 650 | 4/4 | 500 ms |

These data do **not** show that A is the better end-to-end choice. Its median excludes half of the work. Publish the coverage and completion criteria rather than silently imputing time.

[clarkcant #991](https://github.com/digitopvn/clarkcant/issues/991) is the public motivation for this numerical check. It doesn't validate any model or provider ranking. For supported recorded inputs, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is batch transcription; use [the separate end-to-end timing checklist](local-transcript-speed-vs-end-to-end-latency.md) for batch comparisons. No recognizer, third-party recording, or Actor ran for this synthetic example.
