# Compare Markdown converters with transcription enabled

A fast document-to-Markdown result does not tell you how fast a tool can transcribe a recording. Some converters produce only media metadata, some fetch existing captions, and some listen to the audio. If one benchmark path skips that work, its timing does not answer the same question.

In [markitfast issue #15](https://github.com/AwaleSagar/markitfast/issues/15), a contributor asked to compare the optional audio and YouTube paths with those features enabled. The [checked-in benchmark revision](https://github.com/AwaleSagar/markitfast/blob/690ea5ab47e686d0185ac4585a7313b3d50cbf2a/benchmarks/bench.py#L195-L207) explicitly bypasses remote caption retrieval and substitutes empty audio transcript text on the MarkItDown side. That can be useful for a narrower parsing benchmark; it isn't a measurement of completed caption retrieval or speech recognition.

## Benchmark three different jobs

| Job | What counts as a usable result |
| --- | --- |
| Document to Markdown | The required text, headings and tables survive conversion. No transcript is expected. |
| Existing captions to text or Markdown | The expected caption track, language and cue coverage are present for the exact media revision. Auto-generated captions already supplied by the platform are still existing captions. |
| Recording to transcript | The output contains the expected spoken markers over the requested range. Compare equivalent formatting requirements and report whether the speech engine was local or hosted. |

Check video metadata, speaker labels, language translation and timecodes separately if they're required. A translated track is not the original language track. Installing an optional package does not prove its processing path was enabled. [MarkItDown upstream documentation](https://github.com/microsoft/markitdown) describes optional features; validate the effective configuration and the output your benchmark actually produced.

## Keep a small fixture set and reject empty successes

Use an owned or fictional document and short media fixtures with distinctive speech at the start, middle and end. Include one with a known caption track, one with no captions, and one unavailable input as a negative case. Use only inputs and network services you are authorized to process. If you need strictly offline processing, don't count a hosted path as a valid substitute.

Keep the file revision, track, language, software version and enabled features in the record. State whether each run starts cold or reuses a process, model, remote result or download cache. Report the measurement boundary: for example, local parse time versus upload-to-accepted-transcript. Report empty, failed, skipped and unsupported results separately, even when the tool exits successfully.

Suppose one converter returns a heading and video title in 0.2 seconds, while another returns the expected spoken markers in 12 seconds. The first run is not a faster transcription. If both deliver the same accepted artifact, then compare time and, where applicable, measured usage cost per usable output. If no outputs meet the requirement, leave that cost undefined.

A useful comparison can still say one parser is faster on a bounded document workload. Keep that finding, but don't extend it to captions or speech unless the matching work shipped in the measured output. This checklist uses hypothetical fixtures and timings, not published speed, price, or accuracy claims.
