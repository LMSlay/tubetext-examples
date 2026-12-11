# Check which transcription model actually ran for each language

If a provider routes different languages to different models, the name you requested and the model that produced the transcript may not match. Compare the completed results by language and by the model actually used, not by the label on the request.

One [public integration evaluation](https://github.com/Aram2K/Gusan/issues/58) asks to compare providers in English, French and Armenian. For an example of why that matters, see [AssemblyAI's language table](https://www.assemblyai.com/docs/pre-recorded-audio/supported-languages) and [its model response documentation](https://www.assemblyai.com/blog/introducing-assemblyai-stt-3-7): supported languages differ by model, and the API can return the model that handled the job.

1. Pick short clips you have permission to use. Compare systems on the same clip, language, audio version, and timestamp requirement. Track bilingual clips separately.
2. Save the requested model list or default, the returned model and language if available, and the transcript or timestamp result. Record missing fields as unknown. If the API returns an error for a language, keep that row in the report.
3. Count usable outputs and actual provider costs by language. Keep fallback output separate from the requested model's results. Do not treat unknown or rejected examples as runs by the preferred model.

| Synthetic result | Comparison row |
| --- | --- |
| Preferred model requested and returned; cues pass review | Report it under the preferred model |
| Preferred model requested; fallback reported; cues pass | Usable output, credited to the fallback |
| Model field absent; cues pass | Usable output, model unknown |
| Returned language differs from the clip you checked | Review routing or detection before scoring |
| No acceptable transcript was delivered | Keep the failed row and any known charge |

For an API you already use, check its own response schema instead of assuming it carries the same fields as the example above. This is a static evaluation checklist; no hosted test was run and it does not claim TubeText exposes third-party model identifiers.
