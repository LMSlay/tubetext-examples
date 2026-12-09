# A Vercel AI Gateway transcription model is listed, but my client gets a 404

Check three separate things before changing models: the audio task, the gateway's documented request shape, and the adapter's supported operations. A model listing only settles the first of those.

| What you need | What to verify |
| --- | --- |
| Turn a completed recording into text | The model supports file transcription and your client uses the documented transcription method. |
| Show transcript text while an uploaded recording is being processed | The chosen model and client support streaming from a completed recording. This does not establish live microphone support. |
| Transcribe speech while someone is talking | Check the realtime or streaming transcription interface for that model separately. |

[Vercel's GPT Transcribe page](https://vercel.com/ai-gateway/models/openai/gpt-transcribe) shows `transcribe` from the AI SDK with `gateway.transcriptionModel('openai/gpt-transcribe')`. Vercel describes that SDK workflow as accepting a file buffer, base64, or URL in its [audio announcement](https://vercel.com/changelog/realtime-voice-speech-and-transcription-now-supported-on-ai-gateway). Those SDK inputs do not document an upstream OpenAI-style multipart endpoint. The [OpenAI compatibility announcement](https://vercel.com/changelog/openai-compatible-api-endpoints-now-supported-in-ai-gateway) documents chat completions and embeddings; look for separate transcription documentation before assuming a base-URL swap works.

Likewise, the [LiteLLM provider matrix](https://docs.litellm.ai/docs/providers/) lists chat and embeddings for `vercel_ai_gateway/` at the time of writing. LiteLLM's [general gateway endpoint list](https://docs.litellm.ai/docs/supported_endpoints) includes audio transcription, but a route exposed by the proxy does not establish support for every upstream provider adapter. Check the provider table and your pinned adapter release together.

For an existing failing request, record the host and route without query strings, adapter version, operation selected, model identifier, HTTP status, and which layer emitted the response if the logs show it. Do not copy authorization headers, private audio URLs, or recordings into a ticket. A 404 by itself does not identify an unsupported model or endpoint, and a working chat request does not verify transcription.

If the source is a public podcast episode and you only need its existing transcript, check its feed for a transcript link before sending audio to a model. See [how to choose the podcast transcript path](./podcast-transcript-page-html-vs-player-data.md) and the [TubeText podcast transcript Actor](https://apify.com/tubetext/podcast-transcript) for the separate managed workflow. TubeText is not a compatibility layer for Vercel or LiteLLM.

Documentation check only, 2026-12-09. No request was run against an account or billed API.
