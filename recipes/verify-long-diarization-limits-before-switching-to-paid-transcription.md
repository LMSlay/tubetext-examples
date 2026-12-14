# Verify long-audio diarization limits before switching to paid transcription

The same transcription model can have different duration limits for plain text, word timestamps, and speaker labels. Access to a billed project does not make a request outside the feature limit valid.

## Check before sending audio

1. Identify the exact API, model, and required output. For example, [Google’s Gemini Transcribe 1 file API](https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1#feature-support-and-limitations) supports word timing on files up to eight hours, but speaker diarization is limited to 15 minutes per file request, including when combined with word timing. Speaker attribution for three or more speakers is experimental; the live model is not a workaround for diarization. Confirm the actual endpoint and limits rather than borrowing them from a related model.
2. Verify the approved billing project, whether metered use is authorized, and whether that route may receive this audio. An available balance is not approval to switch from free to paid. See [current pricing](https://aistudio.google.com/docs/pricing#gemini-transcribe-1); an estimate is not a cap. If any of those checks fails, stop before upload.
3. Example: a 42-minute interview needs speaker labels and word timing. A single diarized request is outside the documented limit. Use a permitted mode that supports the full recording, or split into sub-15-minute clips with a small overlap and a verified offset map. If the editor agrees to plain text instead, deliver that as a different output; don’t omit labels silently.

## Check the artifact, not just the response status

- Compare known speech near the start, middle, end, and around each cut. Check both words and requested labels. Silence at the end is fine if it matches the source.
- Convert clip-local timestamps onto the original clock; resolve repeated overlap cues by occurrence and timing, not text alone. Keep clip-local speaker IDs unless a reviewer verifies that two clips refer to the same person. Two labels named “speaker 1” are not evidence of identity.
- If a required span or label is missing, mark the output incomplete. Retry only the verified missing span when authorized; don't pay to rerun the whole file just because a response was incomplete.

[Finesub #24](https://github.com/caca2331/finesub/issues/24) asks for an explicit paid selection. A [separate developer report](https://discuss.ai.google.dev/t/gemini-transcribe-1-returns-partial-transcripts-with-no-error-diarization-over-15-min-long-audio/212423) describes successful-looking but partial responses. That report is not a reproduction or a statement about every recording.

This is a static TubeText example, not a provider comparison or a live transcription test.
