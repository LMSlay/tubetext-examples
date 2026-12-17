# Check speaker labels separately from turn timing

A transcript can get the words and turn boundaries right while assigning those turns to the wrong voices. For a two-person podcast, check label consistency before turning labels into speaker names, searchable quotes or show notes.

## A four-turn synthetic fixture

Use two distinct synthetic voices, cleanly alternating with a one-second gap. Record the source spans before mixing; don't use the model's own labels as ground truth.

| Turn | Source interval | Reference voice | Valid labels | Fragmented A | Merged A/B |
| --- | --- | --- | --- | --- | --- |
| 1 | 0–3 s | A | S9 | S9 | S9 |
| 2 | 4–7 s | B | S2 | S2 | S9 |
| 3 | 8–11 s | A | S9 | S4 | S9 |
| 4 | 12–15 s | B | S2 | S2 | S9 |

The correct pattern is **same, different, same, different** relative to the first voice. Swapping S9 and S2 throughout a run is harmless. Fragmentation means A appears under two labels; a merge means A and B share one label. A correct reported number of labels is not proof of correct grouping: **S9, S9, S2, S2** has two labels but groups both voices under both labels.

## Check three things

1. **Timing:** Mark the real starts and ends on the delivered audio, then compare the returned segments with a predeclared tolerance. Use simple clean turns first. Log unmatched speech, silence marked as speech and label changes within a known single-voice turn. Don't mistake a shifted boundary for a speaker change.
2. **Grouping:** Map labels within that result by matching their speech spans against the fixture; never assume the same ID refers to the same voice in another result. Tally reference voice against observed label, including an unknown category. A row spread across multiple labels flags fragmentation; a label column shared by distinct voices flags merging. Weight by actual speech duration if turns vary greatly in length. If a voice changes label halfway through a turn, count both portions instead of hiding it with a majority vote.
3. **Export:** Inspect the same turns in the final document or player. Verify speaker changes still line up and that export did not forward-fill labels into unknown intervals. Check a one-speaker control and, separately, a brief overlap where the output format supports overlapping speakers. Avoid assuming that an option named Auto or an expected speaker count improves every recording.

For a handoff, keep text, timecodes and anonymous speaker IDs separate from any manually confirmed names. Fix a mapping or export bug without retranscribing if the underlying words and intervals are already correct.

[Folio #54](https://github.com/KindTechUK/folio/issues/54) describes a related split/merge case in a two-voice fixture; it was open when checked. This example is a static QA checklist. TubeText's Podcast Transcript has optional speaker labeling; this fixture does not claim a provider run, universal accuracy, named identities or a Folio fix.
