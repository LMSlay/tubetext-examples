# Combine subtitle checker reports without applying fixes

Two checkers can flag the same cue for different reasons. Keep both findings, and keep a missing report from looking like a clean one.

[VisualSubForge issue #340](https://github.com/golgeek/visualsubforge/issues/340) proposes running a group of trusted local checkers against one accepted subtitle document. Its [documented desktop workflow](https://github.com/golgeek/visualsubforge/blob/a0436beac9376810c0ae490904b4f4e48259c152/docs/plugin-desktop.md#L11-L49) already distinguishes read-only checks from fix previews. It also notes that a fix can affect neighboring cues. Combining reports should not change the subtitle file.

## Record what each checker actually covered

- Identify the accepted subtitle revision, matching media cut, relevant scene context, selection and rule settings. An unapplied draft or a check against a different cut cannot clear this revision.
- List the expected checkers before combining results, including any deliberately disabled ones. For each run, keep the checker and version, scope, pages reviewed and status: completed, failed, canceled, missing or stale.
- Keep each finding linked to its source rule and cue. If two rules flag one cue, show two labeled findings. Deduplicate an identical import of the same report, not separate checks that happen to mention the same cue.
- Mark the report partial if anything required failed, was canceled or is missing. Say which parts completed and keep their valid findings. State an all-clear only for the checks and scope actually covered. Playback on the exact delivery cut is a separate check.

## Example: one cue, two findings

In a fictional export, a reading-speed checker finds cue 42 too short, and a scene checker says it crosses a cut. Keep both. Extending that cue could fix the reading-speed issue and make the cut crossing worse. Review any proposed edit separately, including its effect on nearby cues. After accepting an edit, rerun the relevant checks on the new revision.

If the scene checker stopped after the first page, retain the valid reading-speed results and mark scene coverage incomplete. Use only authorized subtitle files and trusted checkers. This example describes report handling, not a tested plugin integration.
