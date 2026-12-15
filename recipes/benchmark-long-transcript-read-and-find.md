# Benchmark first read and find-next in a long transcript

A completed transcription and a usable transcript viewer are different deliverables. Measure when the first text is readable, when the correct final text is reachable, and when search returns the next correct match. Don't use speech-to-text duration as a proxy for any of these.

[Vera issue #450](https://github.com/mbelinkie/vera-research-video-clips/issues/450) proposes a deterministic large-project fixture, including a roughly 30,000-word transcript, to measure first readable text, end scrolling and find-next. It's a proposed test plan, not measured latency or a TubeText runtime result.

## Build an offline fixture

1. Generate synthetic text with stable line or cue IDs. Include identifiable opening and ending markers, repeated search phrases near the start, middle and end, and near-matches that should be excluded under the specified search settings. Record exact expected matches in order. Add unrelated synthetic records as needed, without using customer data or new transcription.
2. Record application version, hardware, viewport, fixture revision and whether the viewer starts cold or already has data loaded. Start timing at the action appropriate to each metric. End first-read timing when the expected text is visible and usable, not when a skeleton or empty editor opens.
3. For reach-end timing, check that the expected final marker is visible, not just that the scrollbar reached the bottom of a placeholder or the current page. For find-next timing, record the next correct anchor, its visible selection, and wrap behavior. If the search feature omits unretrieved pages by design, record that scope instead of expecting full coverage.
4. Check correctness before comparing latency. Report failed or timed-out trials separately; a fast wrong result is not a passing latency. Keep cold and warm results separate. Repeat enough comparable trials before reporting a distribution, and state the sample count and conditions with any threshold.
5. Save the fixture, expected anchor list and recorded event boundaries so a later build can be measured in the same way. If load fails, recover the viewer or index first; don't start another ASR job for a known-good synthetic transcript.

## Synthetic acceptance cases

These are decisions, not live app measurements or timing targets.

| Fixture | Expected decision |
| --- | --- |
| Spinner disappears before expected opening marker is readable | First-read timing has not stopped |
| Correct opening marker becomes readable after import | Record first-read latency |
| Scrollbar reaches bottom while final marker is still missing | Reach-end fails |
| Correct final marker is visible | Record reach-end latency |
| Repeated phrase matches an earlier segment instead of the next expected anchor | Search correctness fails |
| Query advances to the expected next anchor | Record find-next latency |
| Search wraps and selects the known first anchor when configured to wrap | Record correct wrap separately |
| Query with only a near-match returns a false positive | Fail matching before reporting latency |
| Cold and warm results were mixed | Separate before comparison |
| One of several trials timed out | Retain timeout count, don't silently drop it |
| Transcription duration changed but imported text is unchanged | Keep viewer benchmark results separate |
| Synthetic fixture differs between releases | Rerun on the same fixture before comparing |

Report the three viewer metrics separately, with correctness and timeout counts. These results describe the fixture and environment tested, not all transcripts or a vendor performance claim.
