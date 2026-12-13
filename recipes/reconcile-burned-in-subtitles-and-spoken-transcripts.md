# When burned-in subtitles and the spoken transcript disagree

Hard captions show what the viewer saw. A speech transcript records what the speaker said. They may be different on purpose. For a direct quote, confirm the audio; for an audit of on-screen claims, confirm the frame. Don't make one field do both jobs.

## Keep a short review record

1. **Match the source first.** Use the same authorized export and select the actual audio track. Record the clip revision, language and time span. If a cut or offset changed, align the sources before comparing.
2. **Identify the visible text.** Is it a same-language caption, a translation, a summary, a product sticker, a lower third or a title? Repeated text across adjacent frames may be one overlay, not independent confirmation.
3. **Review changes that matter.** Replay names, quantities, negation and anything quoted verbatim. Compare with the frame at that moment. A clear frame can verify a visible label; it can't establish that anyone said it. If the audio is missing or unclear, mark the spoken line unverified rather than borrowing the overlay.
4. **Keep both originals.** Store the proposed edit separately with its reason, accepted or rejected status and source pointer. Also spot-check a few lines that agree: a second file copied from the same ASR output isn't independent evidence.

## Small example

| Source | Evidence at 00:12–00:15 | Decision |
| --- | --- | --- |
| Audible speech, reviewed | “Six approved items” | Use for a direct quote |
| Burned-in English text, reviewed | “Several approved items” | Keep as visible wording |
| Second subtitle export from the same transcription | “Several approved items” | No independent confirmation |

If the audio were inaudible, the quote would stay unverified even though the visible wording is clear. Conversely, a visible “15% off” sticker may matter in an ad review even when it was never mentioned in the narration.

The [Envoy feature request](https://github.com/regrevia/Envoy/issues/93) illustrates why people want both sources. In the reporter's [published comparison](https://github.com/skarn-sec/crosswitness/blob/44c69fbdb436ba9b1891c6c8c201f9dc055cd080/docs/before-after.md), a repetition rule retained a mismatch and missed a useful one-off correction. That's an example, not a measured accuracy rate for other videos.

## Optional Reels input

For Instagram Reels you are authorized to process, the [TubeText Reels output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema) documents separate `transcript`, `timestampedText` and optional `onScreenText` outputs. The latter can include titles and stickers. Treat these as draft inputs, not as automatically aligned or verified evidence. This example is a static review exercise, not an Envoy integration or a demonstration of automatic transcript correction. An accessibility caption deliverable also needs [relevant non-speech information](https://www.w3.org/WAI/media/av/captions/).
