# Check the request route when an audio transcription workflow returns HTTP 400

A workflow can accept a recording successfully and still send the wrong request to its model provider. Check the **actual outbound operation** before re-encoding the recording, changing providers, or retrying the entire workflow.

For this example, file transcription and answering questions about a transcript are separate steps:

| Step | OpenAI request | Input to verify |
| --- | --- | --- |
| Transcribe the completed recording | `POST /v1/audio/transcriptions` | Multipart form with the audio file in `file` and a supported transcription model such as `gpt-transcribe` |
| Answer a question about the transcript | `POST /v1/responses` | JSON with a compatible response model and the transcript text plus the question |

See the [file transcription guide](https://developers.openai.com/api/docs/guides/speech-to-text), [transcriptions request reference](https://developers.openai.com/api/reference/resources/audio/subresources/transcriptions/methods/create/), and [Responses reference](https://developers.openai.com/api/reference/resources/responses/methods/create/). The table describes this two-step workflow, not every audio capability of every OpenAI interface.

## Diagnose one run

1. Capture method, path, media type, model ID, response status, and request ID for each step. Redact authorization, signed URL query strings, uploaded bytes, and transcript text.
2. If transcription went to the answering route, fix the operation selection. Swapping the model name alone does not make the wrapper send a multipart file.
3. If the route is correct, verify that the file part contains the recording, not a URL string, an expired-download page, or JSON from an attachment store. Check the file separately against the documented format and size limits. A 400 on the correct route needs its own error inspection.
4. Keep a failed transcript separate from a successful but empty transcript. Do not send either to the answering step as though it contained verified speech. If answering fails after transcription, retry just the answer from the authorized saved transcript, if available.

## Offline request-shape check

This small fixture checks request metadata only. It sends no API requests or audio and does not validate a model, transcribe a file, or predict an exact service error.

```python
def check(step, path, media_type, input_kind):
    expected = {
        "transcribe": ("/v1/audio/transcriptions", "multipart/form-data", "file"),
        "answer": ("/v1/responses", "application/json", "text"),
    }
    route, encoding, kind = expected[step]
    if path != route:
        return "wrong route"
    if media_type.split(";")[0].strip().lower() != encoding or input_kind != kind:
        return "wrong input"
    return "shape passes"

assert check("transcribe", "/v1/responses", "application/json", "file") == "wrong route"
assert check("transcribe", "/v1/audio/transcriptions", "multipart/form-data", "url") == "wrong input"
assert check("transcribe", "/v1/audio/transcriptions", "multipart/form-data; boundary=test", "file") == "shape passes"
assert check("answer", "/v1/responses", "application/json", "text") == "shape passes"
```

If the source is already a public YouTube video and you only need its available captions, start with the [TubeText caption availability checklist](youtube-caption-api-permission-vs-missing.md). Private recordings, expiring attachment URLs, and live microphone streams are different inputs; a public-video caption lookup is not a drop-in replacement.
