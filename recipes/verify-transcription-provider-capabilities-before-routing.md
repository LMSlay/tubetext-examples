# Check a transcription route before switching providers

A working text response does not prove the same route can deliver word timing, speaker labels, or even a requested language field. Check the exact gateway, model, upstream endpoint and response format before sending media.

[Avenvail's hosted transcription proposal](https://github.com/avenvail/avenvail/issues/342) is an example of a team evaluating this choice, not a released integration or a TubeText compatibility claim. The [OpenRouter STT documentation](https://openrouter.ai/docs/guides/overview/multimodal/stt) gives a concrete example: its `openai/gpt-4o-transcribe` route rejects `verbose_json`. It also distinguishes model-level capability listings from potentially narrower provider endpoints and documents a 25 MB cap for multipart audio, not a universal limit for all request modes. [Vercel AI Gateway's STT documentation](https://vercel.com/docs/ai-gateway/modalities/speech-to-text) shows provider-specific metadata such as Azure phrases and ElevenLabs words rather than one interchangeable output field.

## Before sending audio

1. Write down what downstream consumers actually require: text, segment timing, word timing, speaker labels, or a language result. A subtitle or speaker-labeled export must not be generated from plain text as if those fields came back from the provider.
2. Verify the exact provider route, options, audio format and size limit against current docs. Check the actual destination is authorized for that audio; approval to process locally or on one provider is not approval to send to another. Keep fallback off until an alternate destination and its costs are authorized.
3. Validate the specific response shape before mapping it into your existing schema. Preserve known timestamps including an actual zero; mark missing fields as unavailable rather than inventing values. A provider's real speaker index zero is valid; an absent label is not speaker zero. Keep word timing separate from phrase timing and distinguish a detected language from one supplied as input.
4. Use an approved short sample with known speech boundaries and two distinct speakers for live verification only if you are authorized to run it. Review actual output against the audio and inspect metering separately; an offline example proves only what the validator does.

| Result | What to do |
| --- | --- |
| The route is known to reject the required format | Stop before upload and choose an approved compatible route. |
| Valid text returned but timing or labels are missing | Use it only for text-only work if accepted; do not label it a complete timed or diarized export. |
| Timeout after submission | Check final status and billing where possible before retrying; a timeout is not proof the first request failed or was free. |
| Exact approved route and required fields pass | Validate against the downstream deliverable before switching production. |

If you use TubeText, check the specific Actor's documented input, output and pricing for the mode you chose. This checklist does not establish that a particular gateway or Actor can replace another.
