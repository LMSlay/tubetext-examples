# Verify that saving a project does not discard edited subtitles

A subtitle editor may have two unsaved artifacts: the project, which holds editing state, and the subtitle file viewers receive. The two can have different save paths. An exit prompt that mentions only the project should not silently discard text the editor intended to keep.

In [VisualSubForge issue #332](https://github.com/golgeek/visualsubforge/issues/332), the reporter tried to save edited subtitles while leaving the old project unchanged, but reported losing the edits instead. The [v0.2.0 workflow source](https://github.com/golgeek/visualsubforge/blob/v0.2.0/src/lib/project/project-workflow.svelte.ts#L677-L724) shows separate control paths for quitting and publishing changes. This is a reported behavior in that version, not a live test or a statement that a proposed change shipped.

## Test two artifacts, not one dialog

Make a copy of a project you own or use a synthetic project. Put the text “old subtitle” at one cue. Change it to “new subtitle” and move its start slightly. Separately change a project-only value, such as an editor marker, so you can tell which artifact was written. Record the intended output paths and original contents before starting.

| Intended result | Verify after the operation |
| --- | --- |
| Save both | Reopen both files independently. Confirm the new text and timing in the subtitle and the new project marker in the project. |
| Save subtitle, leave project unchanged | Verify the edited subtitle was saved, the project file stayed unchanged, and any relationship to the older project is reported accurately. If the editor cannot do this, it should say so before exit. |
| Save project only | Verify the new project revision. If subtitle changes remain pending, keep them available or ask explicitly before discarding them. |
| Cancel exit | The editor stays open and both pending edits remain. No silent discard. |
| Save partially fails | Identify which artifact was written and which still needs attention; don't close and claim both were saved. |

A successful toast, updated modified time, or renamed project is not enough. Some editors embed subtitle edits in the project but still need a separate viewer-facing export. Check the exact deliverable that is promised, not a second copy loaded from a cache or a similarly named file.

## Add one failure fixture

In a test copy, make only the subtitle destination unavailable while the project can still be written. Try the same action. Check what the editor reports, which bytes actually changed, and whether you can recover the intended subtitle edits without undoing a valid project save. If the app promises cancellation, confirm the recoverable state before attempting another save.

For an actual handoff, reopen the delivered subtitle in the target player or editor and check the changed cue and timing. Keep the old approved deliverable when a new one is missing or cannot be verified. Don't regenerate captions to repair a save-path problem.

This is a synthetic acceptance checklist, not a patch or a promise about a specific editor's recovery behavior.
