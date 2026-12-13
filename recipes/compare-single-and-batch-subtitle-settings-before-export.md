# Compare single-file and batch subtitle settings before exporting

A batch preset can look like the settings used for one file while sending fewer options to the transcription job. Test one approved sample before processing the full queue.

[Nonoka #22](https://github.com/Ricori/nonoka-sub-x/issues/22) asks for the single-file engine, terminology and speaker options in batch. The [pinned batch request](https://github.com/Ricori/nonoka-sub-x/blob/75d7d8e418841245ec3318845f093decaf162939/desktop/internal/plugins/system/dev.nonoka.batch-transcribe/ui/index.html#L717-L728) sends a smaller set of fields than the [native start path](https://github.com/Ricori/nonoka-sub-x/blob/75d7d8e418841245ec3318845f093decaf162939/desktop/frontend/src/components/TranscriptionDialog.tsx#L514-L540). The [batch export code](https://github.com/Ricori/nonoka-sub-x/blob/75d7d8e418841245ec3318845f093decaf162939/desktop/internal/plugins/system/dev.nonoka.batch-transcribe/ui/index.html#L811-L837) also has a fallback that can write two SRTs instead of one bilingual file. That branch is documented in source, not confirmed for the reporter's run.

1. Record the exact media cut and audio track. List what must carry over: engine, language, approved terminology, speaker separation or correction, and the delivery format. Separate optional preferences from requirements.
2. On the same short, authorized sample, compare the single-file and batch **effective** job settings where the app exposes them. A copied preset is not evidence that the batch path sent or the engine accepted it. If a required option is not exposed, mark it unverified rather than guessing.
3. Open the actual exports in the receiving tool. Check a known term, cue timing, speaker representation and expected number and role of files. A format extension does not establish the presence of speaker labels or styling.
4. Preserve the approved single-file result. If the batch output fails a requirement, resolve the mismatch before paying for the rest instead of silently dropping the setting or overwriting the approved file.

For a fictional two-speaker training clip, an SRT with both voices labeled in text can satisfy a label-only requirement. It does not replace a reviewed styled export when the recipient needs distinct visual speaker styles. Likewise, two correct monolingual files do not satisfy a delivery contract for one bilingual file unless the recipient accepts that change.

This checklist does not establish product integration, runtime behavior on a particular installation or support for an export format.
