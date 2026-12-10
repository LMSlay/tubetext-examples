# Measure first-use browser transcription separately from warm runs

A browser transcription demo that finishes in 5 seconds with a loaded model may take 26 seconds for someone opening it for the first time. Measure both before deciding whether a browser model is fast enough for a workflow.

## Use the same recording in three states

| State | What's already available? | Measure |
|---|---|---|
| First use | Neither model files nor a running model session | File download, model startup, audio processing, and time to usable output |
| Cached files, fresh session | Files cached, but the model is not loaded in the worker | Startup, audio processing, and time to usable output |
| Warm worker | Same model session already loaded | Audio processing and time to usable output |

For example, [Transformers.js v3.8.1](https://huggingface.co/docs/transformers.js/v3.8.1/api/env) defaults to using the browser Cache API for model files if available. A cache hit for model files is not proof the current page already has a live model session. Confirm cache state and worker state separately. Use a fresh test profile, not deletion of a working user's browser data. Use uncached *transcript output* in all three states, so the warm case is still transcribing.

Record browser, device, backend (such as WebGPU or WASM), model revision, quantization, clip duration and quality. Start measuring at user action and stop at the first usable cue and at the completed transcript. Use a monotonic timer such as [`performance.now()`](https://developer.mozilla.org/en-US/docs/Web/API/Performance/now). If warm runs make up most recorded samples, report first-use and warm percentiles separately rather than presenting a pooled median as first-use experience.

## Example: identical output, different wait

Suppose the first use downloads for 14 seconds, initializes for 7 seconds and takes another 5 seconds to return a transcript. With files cached but no running worker, that becomes 12 seconds; with a ready worker, 5 seconds. In a synthetic set of 100 sessions with 10 first uses and 90 warm runs, the median is 5 seconds, even though all 10 new users wait 26 seconds. These are illustrative numbers, not measured performance.

Check a short clean clip and one clip with jargon or noisy speech. Include a completion check (not just any text) before comparing with offline or hosted transcription. If caption reuse is an option, keep it separate: returning an existing caption file does not measure speech-to-text speed.
