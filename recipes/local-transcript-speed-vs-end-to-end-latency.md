# Measure transcription-engine speed separately from delivery time

Choose a fixed, authorized clip and an exact readiness test: the requested language, usable text, and, if required, the subtitle file actually open in the caller. Run cold and warm cases separately. Include failed or timed-out attempts in the report instead of silently dropping them.

- **Engine timer:** Start after decoded audio is ready; stop when the engine returns its final result. Report the boundary, model and device. Engine real-time factor is engine seconds divided by audio seconds, not total latency divided by audio seconds.
- **Caller timer:** Start before opening or submitting the input. Stop once the caller validates the output it will actually use. Time visible milestones such as decode completed, result detected and file read, or label them unobserved. Use elapsed time from one [monotonic clock](https://www.w3.org/TR/hr-time-3/) for the caller's measurements. Don't subtract a server timestamp from a local timestamp to estimate queue time.
- **Read the result:** A capped poll interval can delay when the caller sees completion. Report the interval and whether the endpoint was detected by polling or another mechanism. If multiple stages overlap, don't sum them as if they were sequential.

**Synthetic example:** On a 60-second clip, engine A takes 3 seconds but its workflow takes 18 seconds to yield usable output. Engine B takes 6 seconds but its workflow delivers in 12 seconds. A has the lower engine factor (0.05 vs 0.10); B is faster for the caller in this example. Nothing here assigns the gap to the queue or network.

For an existing hosted workflow, [Apify's run endpoint](https://docs.apify.com/api/v2/actors-run-get) supplies run status and timestamps. Use them as diagnostics, not a substitute for validating the output on the caller side. For supported public videos, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) can return captions or audio-generated text; label those paths separately and don't compare caption retrieval to engine speed. TubeText Labs maintains the Actor. No real benchmark or Actor run was performed.
