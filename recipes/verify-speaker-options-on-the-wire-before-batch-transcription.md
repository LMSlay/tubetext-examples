# Verify speaker options on the wire before batch transcription

If your transcript comes back as plain text without speaker turns, check the request your SDK actually sends before retrying the whole batch. A typed option, an accepted request, and accurate speaker labels are three separate checks.

## A concrete example

[Pollinations #22351](https://github.com/pollinations/pollinations/issues/22351) documents a gap between the API and TypeScript SDK. In the [pinned client](https://github.com/pollinations/pollinations/blob/c42f940d09308d31a0c91b807651c36ec44ede5c/packages/sdk/src/client.ts#L1566-L1616), the formatter can send the response format, but it has no serialization for the speaker count. The [server](https://github.com/pollinations/pollinations/blob/c42f940d09308d31a0c91b807651c36ec44ede5c/gen.pollinations.ai/src/routes/audio.ts#L4336-L4355) accepts a positive count with `diarized_json`. The proposed [SDK patch](https://github.com/pollinations/pollinations/pull/22356) checks form fields with mock requests. A transport test verifies what leaves the client; it cannot tell whether the model got the turns right. Check your installed version before applying the example.

## Before the batch

1. **Check the endpoint and model.** Confirm the actual model route, the diarized response format, and whether the provider accepts a speaker count. Check what the count means for that provider: [AssemblyAI](https://www.assemblyai.com/docs/pre-recorded-audio/label-speakers#configuration) documents an exact count, so leave it unset if you don't know. Don't assume gateway options work on every upstream model.
2. **Inspect the final multipart keys.** In a local mock, use a fictional fixture to test both the client method and the convenience helper, if both are used. Assert the intended model, format, and count. When the caller doesn't set a count, assert that the field is absent, not zero, null, or a default guess. Preserve the existing plain-text request path. Don't dump credentials, audio, headers, or full bodies into logs.
3. **Check the delivered speaker turns.** Before enabling a bulk workflow, run a small sample you have permission to use, under your normal test budget. Check structured speaker fields, timestamp units, and where each person actually speaks. Two labels for a two-person recording still fail if a turn goes to the wrong label. An unknown label calls for review; letter labels are not names or stable identities across recordings.
4. **Separate fallback from success.** A plain transcript can be retained when usable, but mark speaker labels as missing. Don't silently switch providers, retry the entire batch, or mark the requested diarized output delivered.

### Fictional acceptance cases

| Observation | Decision |
| --- | --- |
| Caller sets count 2, captured request omits it | Transport fails; hold the batch. |
| Count is unknown, model supports optional count | Omit it; validate speaker turns on the sample. |
| Request has count and format, mock returns only one label | May pass the transport test; speaker output still unverified. |
| HTTP 200 returns text but no speaker segments | Keep usable text; speaker requirement not met. |
| Timestamps are valid, two labels exist, a reviewed turn is assigned to the wrong person | Speaker QA fails. |

This checklist concerns the interface you actually use. It doesn't claim TubeText implements these specific fields or that the proposed SDK patch has been deployed.
