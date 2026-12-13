# Measure audio decoding before scaling transcription

If a transcription API slows down, measure what happens before inference. Adding GPU capacity won't fix CPU decoding if the decoder is the stage holding up requests. A decoder microbenchmark alone can't tell you which stage limits completed transcriptions.

## What one report shows

In [vLLM #73942](https://github.com/vllm-project/vllm/issues/73942), an operator reported about 3.93 ms versus 0.15 ms for two decoding backends on one synthetic eight-second PCM WAV. That is a decoder measurement, not a comparison of full API latency, speech accuracy, or cost. The pinned [speech endpoint](https://github.com/vllm-project/vllm/blob/62d4bc3c7e33b1b6c906e233e6af2d3506c482ca/vllm/entrypoints/speech_to_text/base/serving.py#L166-L189) and [audio loader](https://github.com/vllm-project/vllm/blob/62d4bc3c7e33b1b6c906e233e6af2d3506c482ca/vllm/multimodal/media/audio.py#L425-L477) also illustrate why a setting for one route may not control another. Verify the installed version and actual backend before comparing results. Don't infer a release or default change from a pending patch.

## Measure the path the user actually calls

1. **Keep the work comparable.** Use short and long fixtures you have permission to process and include the formats you must support. Match source bytes, track, sampling and channel requirements, request route, concurrency, worker resources, and output format. Separate warm-up from steady-state runs.
2. **Measure bounded stages.** Track queue wait, read and network time, decode and resampling, model work, and serialization. Where stages overlap, measure the end-to-end clock directly; don't add independent stage medians. Verify the decoder that actually ran, and report whether it fell back.
3. **Check audio and delivery.** Compare expected duration, sample rate, channel handling, and audio clocks in the actual decoded stream. Check accepted transcript coverage and format, not just HTTP status. Include failed, timed-out and retried work in the comparison; an unsupported file skipped quickly isn't a faster successful transcription.
4. **Spend only against a measured bottleneck.** Compare valid results per second, slow-end delivery latency, CPU/GPU resource use, and cost per accepted result at the same load. If decode improves but users wait longer in the queue, don't call it a win. A backend change that passes PCM but breaks an input format you promise isn't ready.

## Fictional example

For one request with sequential, non-overlapping stages, suppose queue wait takes 16 ms, decode 8 ms, inference 17 ms, and other work 3 ms: total 44 ms. Halving decode saves 4 ms, so the same request takes 40 ms if nothing else changes. If queue wait climbs to 22 ms, the new total is 46 ms despite faster decoding. Measure the real end-to-end result under load before attaching a savings estimate.

This is a diagnostic checklist, not a TubeText backend claim or a recommendation to switch decoders. No external transcription is needed to work through the example.
