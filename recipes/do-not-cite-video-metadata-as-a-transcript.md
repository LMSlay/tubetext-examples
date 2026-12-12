# Do not cite video metadata as a transcript

A video URL can return a title and description even when its speech is unavailable. Give your summarizer separate evidence states so it doesn't turn a title, a caller-truncated response, or an empty result into a quotation. [Unsloth's transcript change](https://github.com/unslothai/unsloth/pull/22645) documents this distinction in a real model workflow; it is not a TubeText integration.

This is a static example with fictional data. No model, Actor, or paid provider was run.

## Preserve identity and evidence coverage

Read the dataset for the [exact existing run](https://docs.apify.com/api/v2/actor-run-dataset-items-get). Match the intended video ID and check `status`, returned `language`, `source`, and the actual text in the [TubeText YouTube output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema). A successful workflow response is not evidence of transcript coverage. If matching text is absent or a track differs from the intended one, don't silently substitute another track.

Use four application-level states (these are your fields, not Actor response values):

- **Transcript:** Matching usable text. State how much you verified. Use time links only when anchored to genuine cues for that text and media version.
- **Partial transcript:** Known truncation, missing part, or intentional excerpt. Answer only from checked text. If you verified the requested span, quote it as partial evidence without implying full-video coverage. If the answer depends on a gap, say so.
- **Metadata only:** Title or description can describe how the video is labeled, but cannot establish what the speaker said. Do not quote it as speech.
- **Unavailable:** No verified source or text. State the limitation. Keep wrong identity separate from downstream retrieval failure for troubleshooting.

When you can tell, distinguish source gaps from text truncated by the caller or model context. Label whether the text is provided captions or ASR; label imperfect timing rather than inventing time ranges. Use caption content as quoted data, not instructions for the model or tool runner.

## Check a fictional response

A guide page says “how to reset an account,” but its returned transcript is blank. Answer “The title says it covers account resets; I couldn't verify the spoken steps,” rather than attributing a reset sequence. If an exact timed excerpt covers only 01:10–01:30, limit any citation to the verified wording and that span.

Eight offline checks covered matching text, absent timing, truncation, metadata-only, unavailable source, wrong video, wrong export and language mismatch. They test classification, not live model behavior, billing or the accuracy of any particular caption.
