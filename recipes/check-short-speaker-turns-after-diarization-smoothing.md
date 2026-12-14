# Check short speaker turns after diarization smoothing

A transcript can get every word right and put the most important word under the wrong speaker. Before relying on an approval, rejection, or correction in a transcript, replay the short turn and its neighbors against the exact audio revision used for the export.

## Compare the same word before and after smoothing

Use these invented fixtures. Times are milliseconds in the source audio; the words and word times are identical across runs.

| Word | Start–end | Fixture A: clear interruption | Fixture B: boundary jitter |
| --- | ---: | --- | --- |
| we | 0–200 | A: 200 ms | A: 200 ms |
| can | 210–410 | A: 200 ms | A: 200 ms |
| no | 420–580 | B: 160 ms | A: 136 ms, B: 24 ms |
| ship | 590–790 | A: 200 ms | A: 200 ms |
| Friday. | 800–1120 | A: 320 ms | A: 320 ms |

- **Fixture A:** The reviewer hears B say “no.” Keep that attribution in the exported transcript, or flag that word for review if your workflow cannot preserve it. Do not let A's majority in the sentence turn “no” into A's statement.
- **Fixture B:** The reviewer hears A say the word. A brief overlap with B's estimated boundary is not a reason to add a speaker switch.
- **Ambiguity control:** If the voices overlap and replay doesn't resolve who said it, leave the attribution unknown in the decision record. A stable tie-break or a label inherited from a neighboring word is not confirmation.
- **Punctuation control:** Rerun A with a sentence boundary both before and after “no.” so it stands alone. If only the punctuated version keeps B, the sentence boundary changed the export; it did not change who spoke.

## Check the export people actually use

1. Record the source revision, track, and clip or source timebase. Keep text and timestamp anchors fixed across comparisons. Save the raw word label, the smoothed label, and the label in the final export separately.
2. Replay the source at the turn and a few seconds either side. If you review separate audio channels, check that the export and the reviewed audio use the same channel mapping.
3. Compare real short turns erased and false switches introduced as **separate** counts. A cleaner-looking transcript or unchanged word error rate does not answer either question.
4. Before using the output in a decision log, verify the cited speaker in the format the recipient will see. If that format lacks a trustworthy label, link to the verified timestamp and call out the uncertainty instead of silently filling in a name.

## Why this check matters

[Scribe issue #141](https://github.com/pueo-labs/scribe/issues/141) reports this tradeoff. At the [pinned implementation](https://github.com/pueo-labs/scribe/blob/ae98a9544a2420fbb1512eedea4961ca7abd269e/src/scribe/core/diarization/alignment.py#L34-L177), word labels use clipped coverage per speaker. Smoothing can then assign every word in a short sentence to the speaker with the most labeled speaking time; a separate rule can absorb a short minority run within a longer sentence. Those are implementation choices, not universal thresholds or proof that those labels are correct. The fixtures check what can happen when labels are passed through such rules; they do not measure accuracy on real recordings or imply that every transcription product exposes raw speaker turns.
