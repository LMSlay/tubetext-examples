# Why an audio transcription workflow fails when it sends `language=auto`

A workflow may use **Auto** as a setting without that word being a valid API value. For the [OpenAI transcription endpoint](https://developers.openai.com/api/reference/resources/audio/subresources/transcriptions/methods/create/), the input-language hint is optional. When you know the spoken language, use an ISO 639-1 code such as `es`. With automatic detection, omit the field rather than sending the literal string `auto`.

| Workflow choice | Outgoing transcription form |
| --- | --- |
| Auto or not specified | No `language` part |
| Spanish speech | `language=es` |
| English output from Spanish speech | This is a translation requirement, not an English input-language hint. Choose a workflow that explicitly supports translation. |

## Check the request without resending the recording

Inspect the outgoing field names on a local test or a redacted request trace. If an empty UI field still becomes `language=auto`, correct the provider-specific mapping. Keep the media, model and other options unchanged in your comparison. Don't print full multipart bodies or credentials, and don't automatically retry an invalid request. Other APIs may implement a different contract; this mapping applies to the linked endpoint.

This table is a static fixture, not a recorded API test. If your input is an authorized public podcast episode rather than a local recording, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) documents detection of the spoken language for its supported feeds and Apple Podcasts links. That product is a separate workflow, not a fix for an OpenAI request or a guarantee that short or multilingual samples will be identified correctly.

Related: [OpenAI file transcription and translation guide](https://developers.openai.com/api/docs/guides/speech-to-text).
