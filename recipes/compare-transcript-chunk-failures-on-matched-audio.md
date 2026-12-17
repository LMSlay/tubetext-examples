# Compare failed subtitle or transcript chunks on matched audio

If two recordings of the same meeting produce different transcription failures, compare the same source interval before comparing whole-run error rates. Different durations, chunk boundaries and capture paths can change the denominator. A repeated phrase can be intentional speech or a delayed duplicate; repetition alone does not establish echo.

## Use the same interval and settings

1. Pick one interval where the failing output and the recording both exist. Align the recordings to a shared audible marker and record any offset. Hold the recognizer, language, model version, chunk edges and configuration constant.
2. If you control the sources, preserve three separate inputs from that interval: microphone only, remote only and their mix. Do not label an extracted mix as an isolated track. Keep the original recordings unchanged.
3. Give every test chunk a stable interval ID. Compare expected speech, returned transcript and explicit failure side by side. Separate actually silent input, a missing or failed chunk with speech, a legitimate repeated phrase and a suspected time-shifted duplicate.

| Synthetic case | Evidence to record |
| --- | --- |
| Microphone says a phrase twice on purpose | Two audible utterances, both retained in the transcript. |
| Remote phrase is also audible later on microphone track | Locations and measured delay in both source tracks. This is evidence of a duplicate in this fixture, not a diagnosis on someone else's recording. |
| Recognizer returns no text for an audible chunk | Interval and failure status; mark this portion incomplete before generating minutes. |
| Chunk contains only silence | No words expected; do not count this as missing speech. |

Compare counts over the same matched chunks, report the numerator and denominator, and keep any unmatched portions separate. If changing audio inputs or settings changes the result, document the specific change; regenerating a summary from the same incomplete transcript does not restore absent input.

The [public report](https://github.com/stellar-aiz/doggies/issues/307) motivating this check includes different capture conditions and chunk counts; it does not isolate a cause. These examples are synthetic and were not run in that app. TubeText can provide timed transcript exports for supported recorded sources; it is not a live capture or echo removal tool.
