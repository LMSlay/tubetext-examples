# Verify the original and unsaved subtitle edits before retrying a save

A failed save may leave both a usable original and an edited version still open in the editor. Before retrying, protect them separately. A second save is not the right first step if the destination file changed while you were editing.

1. **Keep the edited document open.** Do not close or reload it until you have preserved the edits separately. Use an approved local recovery or Save As destination if available. Choose a new name and check that the copy opens and contains the pending edits. If you cannot make a verified copy, keep the document open and mark recovery as unresolved; do not claim the edit is safe.
2. **Identify the previously approved file.** Check the exact destination path and the original revision or a trusted backup. A file at the expected path is not proof that its contents are unchanged. If it changed, is missing, or you cannot establish its identity, keep the edited recovery copy separately and reconcile the versions before replacing anything.
3. **Retry only after both versions are accounted for.** Use the editor’s supported workflow and only write to a destination you are authorized to update. Do not delete the original, force replacement, or change permissions simply to get past an error.
4. **Read back the result.** Reopen the saved copy in a separate view. Check the intended edits, cue times, unchanged cues around the edits, and the destination path. A success notification does not establish that the correct file was saved.

| What you can verify | Next step |
| --- | --- |
| Original intact, recovery copy opens with pending edits, and destination still matches | A normal retry may be appropriate; read back afterward. |
| Original path now contains a different revision | Keep both versions and compare before replacing. |
| Pending edit still open but recovery copy is not verified | Leave the editor open; don't close, reload or assume the unsaved work survived. |
| Save succeeded but the file reopens with old cues or from a different path | Treat as unverified; preserve both copies and resolve the discrepancy. |

**Example:** An invented project has an approved subtitle file and an open timing correction to cue 24. Save the correction separately, then check whether another editor already updated the original. If it did, compare the two versions and apply the correction to the approved revision only after the conflict is resolved.

[VisualSubForge issue #389](https://github.com/golgeek/visualsubforge/issues/389) reports an intermittent save failure and a controlled test in which the original and pending edit were retained. That does not establish the original failure's cause or guarantee recovery in a different editor. This checklist was exercised against 12 synthetic decisions; no file lock, permission change, or live editor test was performed.
