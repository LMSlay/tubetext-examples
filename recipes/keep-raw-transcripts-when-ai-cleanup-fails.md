# Keep the raw transcript when AI cleanup fails

If a dictation app says “success” but pastes a quota message, check whether it saved the original words before recording or transcribing again. Speech recognition, cleanup and delivery are separate steps. A successful history entry does not establish that the text you received is usable.

A [Voxt report](https://github.com/sgl-project/sglang-omni/issues/5187) describes a valid raw transcript and a paste containing a quota error. A [draft fix](https://github.com/sgl-project/sglang-omni/pull/5220) reproduces similar output in a local test. The original response from the service was unavailable, and a draft fix is not a released patch.

## Recover the right version

1. **Match the actual attempt.** Use the recording or attempt ID where available. Check the destination: the pasted text, exported file or saved document, not just the activity badge. For a batch, check which item failed. A successful neighbor is not a substitute.
2. **Save the raw text separately.** If the raw draft matches the recording, keep it with its timestamps and mark it “raw draft; cleanup failed.” Preserve any earlier approved copy. Don't replace it just because a newer attempt exists.
3. **Decide what to retry.** If the raw text is sound, edit it yourself or retry only cleanup in a tool that supports that. If the raw text is incomplete, inspect the approved source and recover the missing portion if possible. Start another transcription only if usable original text is missing and processing the source is authorized.
4. **Check what will actually ship.** Reopen the destination and compare it with the selected draft, including the end. Verify names, numbers and timestamps against the recording before sharing or marking it approved.

| What you find | What to keep or do |
| --- | --- |
| Destination contains a provider error; correct raw draft exists | Preserve the draft, don't publish the error, and redo only editing or cleanup. |
| Someone dictated an error message or JSON on purpose | Compare against the audio. Keep genuine speech; don't delete text just because it looks like a service error. |
| The history shows success, but nothing was pasted | Check whether the exact attempt was saved. Recover that draft instead of using a different recording. |
| The current draft can't be tied to the source | Keep it out of the approved export until the attempt and recording are verified. |

If a supported recording legitimately needs a new transcript, [TubeText's podcast and video Actor output schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) lists transcript and timestamped fields. It does not recover dictation history or retry another app's cleanup. Use only recordings you are allowed to process, and don't include private speech, credentials or full provider logs in public bug reports. The table uses examples, not a live service test.
