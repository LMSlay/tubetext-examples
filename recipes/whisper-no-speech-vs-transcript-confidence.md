# Don't use Whisper's no-speech score as transcript confidence

A segment can contain clear speech with a misspelled name. A segment with long pauses or music can also produce a line that sounds plausible but was never spoken. One score does not settle both questions.

In the [OpenAI Whisper reference implementation](https://github.com/openai/whisper/blob/main/whisper/transcribe.py), the transcription path considers `no_speech_prob` alongside `avg_logprob` when deciding whether to skip a window. The former is a no-speech signal; the latter describes the decoded tokens. Neither is the measured accuracy of the final words, and token scores aren't an interchangeable confidence scale across providers or models. Some hosted exports don't expose either field.

## Separate two kinds of review

| Synthetic case | What to check |
|---|---|
| Audible words, correct sentence structure, uncertain guest name | Listen at the cue start and verify the spelling against an authorized source. Don't discard the cue based on the name alone. |
| Unaccompanied music or silence, but output contains dialogue | Listen across the whole window and its edges before treating the line as a quote. Keep the original output for troubleshooting. |
| No cue over audible speech | Check whether the segment was skipped, dropped in export, or outside the source interval. An absent cue alone doesn't identify which stage failed. |

For a review queue, record separately whether speech was verified and whether the emitted text was verified. Compare a clean speech clip, a difficult proper noun, and a genuinely speech-free interval. Only tune an existing rule against labeled samples if your workflow needs it. The table is a set of synthetic checks, not a live transcription benchmark or a claim about a particular hosted Actor.
