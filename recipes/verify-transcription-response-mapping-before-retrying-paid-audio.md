# Verify transcription response mapping before retrying paid audio

A successful server request can still leave the client with no transcript. Before paying to transcribe the same audio again, trace one completed chunk through the response parser and the screen or export that should receive it.

1. **Keep one reference chunk.** Record its chunk ID, session ID, and expected destination. Compare the same chunk and session at every step. A successful response from an earlier chunk does not explain a later failure. Keep real bodies and audio private; use fabricated text when sharing a fixture.
2. **Read the actual response.** Verify the status, content type, and body structure for that chunk. Determine whether the client expects a non-streaming JSON object, plain text, or event stream. HTTP 200 alone does not prove a transcript was delivered. A JSON error object or an empty body can also arrive with that status.
3. **Check the configured field.** For a non-streaming client mapping a top-level field named `text`, a fabricated response like `{"text":"The elevator is on the left."}` is a positive fixture. `{"result":{"text":"The elevator is on the left."}}` or `{"text":["The elevator is on the left."]}` should not be treated as the same contract. Check that the extracted value is a nonempty string, unless the provider explicitly reports a valid no-speech result. Use the captured, authorized response or a fixture in an existing local test harness if available, without resending audio.
4. **Check what happens after parsing.** If the expected string was extracted, look for the same chunk in the handoff and the correct session’s UI or export. If the client exposes neither stage, mark the failure boundary unverified. Do not guess that the response path is wrong or tag the audio as empty.
5. **Retry only the missing work.** If a reviewed transcript already exists and your workflow supports importing or replaying it safely, reuse it. Correct a verified contract mismatch before retrying; a failed handoff alone is not a reason to retranscribe a whole recording.

| Evidence for the same chunk | First check |
| --- | --- |
| Non-success status or explicit error payload | Provider error or request configuration |
| Success response, wrong format or missing/mistyped field | Response contract and parser |
| Nonempty text parsed, expected destination still empty | Session routing and client handoff |
| Wrong chunk, or cannot see the parsing/handoff boundary | Attribution unresolved; gather evidence before retrying |

[Pluely issue #326](https://github.com/iamsrikanthnani/pluely/issues/326) reports this symptom for a local service returning a top-level `text` value with HTTP 200. The [vendor’s configuration guide](https://docs.pluely.com/docs/settings/add-speech-to-text) describes custom response mapping. The report does not establish where that client failed. The examples above are static fixtures, not a tested workaround or an integration claim.
