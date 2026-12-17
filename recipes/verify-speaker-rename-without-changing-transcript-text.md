# Verify speaker renaming without rewriting what people said

Changing a diarized speaker's display name should not search and replace the transcript. Test speaker metadata, spoken words and hand-written notes as separate layers. Keep a copy of the original revision before trying a merge.

## Synthetic control

Use three made-up speaker IDs: A displays as **Mira**, B as **Miriam**, and C as **Speaker 10**. Put the phrase “Miriam asked Mira to check the data” in a cue assigned to A, give that cue a fixed time, and put “Ask Mira about Speaker 10” in a manual note. Add a second cue assigned to B and a third assigned to C.

Rename A to **Marina**. The first cue's speaker heading should display Marina. The two names in the spoken phrase must remain Mira and Miriam, and the manual note and cue time must stay unchanged. B and C should keep their original assignments and labels. Check the stored transcript text separately from the visible heading; a rendered export can include both.

## Test the related operations independently

| Operation | What may change | What must be checked separately |
| --- | --- | --- |
| Rename A | Display metadata for A | Stable speaker ID, all cue texts and times, unrelated headings, manual notes and edit flags remain unchanged. |
| Intentionally merge A into B in a separate test copy | The chosen cues' speaker assignments or merge mapping, per the editor's documented scope | Original cue IDs, text, timing and source revision are recoverable; unrelated C stays independent. |
| Change a previously dismissed person's display name | Their display name | If dismissal is identity-based, the same stable person ID remains dismissed rather than becoming a new suggestion. |
| Undo a rename or merge | The targeted metadata or assignments return to the prior state | Reopen and re-export. Original words, notes and timecodes match the control; no unrelated edits disappear. |

Compare machine-readable cue IDs, times and words before and after. Then inspect the actual notes view and exported transcript. If generated headings use display names, they can be refreshed separately, but preserve human-written notes and direct quotations. Add a negative control with similarly named speakers such as “Speaker 1” and “Speaker 10”; neither substring matches nor full-word replacement are a substitute for editing speaker metadata by ID.

If an editor changed the actual speech text, restore the reviewed revision or an authorized original export before applying the label correction again. Don't pay to retranscribe words you can recover. TubeText can provide source transcripts for supported inputs; this example doesn't claim it renames or merges speakers in another editor.

[Nojoin #1325](https://github.com/Valtora/Nojoin/issues/1325) documents this failure mode and was open when checked. The control above is synthetic; no editor or TubeText run was performed.
