# Check both sides of a batch narration cut

When one long narration file is split into smaller clips, listen to the **end of the previous clip and the start of the next one**. A clean-looking transcript can miss a syllable that leaked across the cut.

## Compare three things at the same boundary

1. Keep the approved text and stable clip IDs in order. Find the seam in the original continuous narration. Listen for the final word of clip A and the complete first word of clip B. If the continuous source already misreads or omits the first word, flag a narration issue before changing the cut.
2. Play the delivered clip A on its own through the tail. Then play clip B on its own from the first audible sound. Listen at normal speed, then replay the seam if it is unclear. Jaw clicks, planned breaths and room tone are not automatically speech from the next segment. If necessary, also play A then B as a pair, but do not let sequential playback replace the isolated listens.
3. Record both outcomes separately: **B starts whole / clipped / unclear**, and **A ends clean / contains next speech / unclear**. Mark suspected fragments as uncertain when they cannot be identified. Use automatic transcription, if already available, as a cue to listen; no extra recognized word is not proof of a clean tail.

| Continuous source | A tail | B first word | Action |
| --- | --- | --- | --- |
| Correct | Clean | Whole | Accept this seam. |
| Correct | Clean | Clipped | Review B onset and the actual export boundary. |
| Correct | Next speech | Whole | Review A tail; do not shorten B. |
| Correct | Next speech | Clipped | Inspect the shared boundary and recheck both exports after any recut. |
| Already missing the word | Any | Missing | Review the continuous narration; recutting cannot restore missing speech. |

Keep timestamps and clip identifiers in the handoff. Do not pad every clip blindly: padding across a neighboring word may trade one defect for another. Check the beginning of the first clip and the end of the last as separate edge cases. After any recut, listen to both affected exports again.

[UNICEF ADT Studio #1384](https://github.com/unicef/adt-studio/issues/1384) reports first-word damage in four of 19 clips in one Spanish sample, and fragments noticed by listening that were not reported as whole extra words by the isolated transcripts. This procedure is a static QA example, not a reproduction, timing diagnosis or verified app fix.
