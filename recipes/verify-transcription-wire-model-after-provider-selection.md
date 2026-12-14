# Verify the transcription model sent after provider selection

A green connection check doesn't prove a transcription request uses the selected model. The check may use a different endpoint or accept an expected error for a request with no audio. Check the provider-facing model field before retrying or changing providers.

1. Record the selected provider, backend route, app version and intended model variant. Use the current official documentation for that endpoint to verify the exact ID it expects. The UI label, a locally saved alias and the API ID can differ.
2. In a local mock or redacted request capture, inspect the resolved provider and the serialized model field for the transcription route. Do not log keys, signed URLs, audio or transcripts. Test the first selection, reopening saved settings, reconnecting and retrying; a stale alias can return on only one of these paths.
3. If the route or ID is wrong, keep it blocked until you can verify the intended mapping. Do not silently change the model, switch providers, or reuse approval for an unrelated route. If a real test is authorized, verify it produced a usable transcript and the requested fields; a successful connection is a separate result.

| Synthetic check | Expected decision |
| --- | --- |
| Direct Cohere selection “Transcribe 2” resolves to `cohere-transcribe-2.0` | The documented ID matches the intended variant; actual transcription remains untested. |
| Nano is selected but the full model ID is sent after reconnect | Fail the configuration check even if both IDs are valid. |
| The UI reports connected after a deliberate no-audio request returns 422 | Record probe result only; do not conclude the transcription route or model works. |
| A stored alias is unknown on the current route | Ask for a valid selection instead of sending the alias or falling back. |

[OpenWhispr #3804](https://github.com/OpenWhispr/openwhispr/issues/3804) illustrates this on its direct Cohere route. The [v1.12.6 helper](https://github.com/OpenWhispr/openwhispr/blob/5f6c3ae89318d8ab67d6d7c79106a2f70d760db3/src/helpers/cohereTranscription.js#L101-L141) forwards the resolved ID to the form; the [connection check](https://github.com/OpenWhispr/openwhispr/blob/5f6c3ae89318d8ab67d6d7c79106a2f70d760db3/src/helpers/providerConnectionTest.js#L709-L727) deliberately accepts 400 or 422 from its no-audio probe. [Cohere's documented IDs](https://docs.cohere.com/v2/changelog/transcribe-2) are examples for its own API, not a rule for every proxy or provider.
