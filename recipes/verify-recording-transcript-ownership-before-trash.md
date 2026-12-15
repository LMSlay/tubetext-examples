# Verify recording-to-transcript ownership before opening or moving a file to Trash

A failed transcript job can still leave a usable recording. If two meetings started in the same minute, the timestamp can help find rows in the interface, but it cannot tell you which row owns a transcript.

## Build a safe three-row fixture

Use synthetic audio and text in a disposable workspace. Do not delete real meeting files to test this.

| Recording | Start | Expected transcript |
| --- | --- | --- |
| `rec-a` | 10:05:04 | `text-a`, with a unique test phrase |
| `rec-b` | 10:05:29 | None; keep its recording folder |
| `rec-c` | 10:05:48 | `text-c`, with a different test phrase |

Repeat with the surviving transcript in the next minute, then with the same display name for both recordings. Repeat the check after reloading the UI and in the CLI, if present.

1. **Open transcript:** Resolve the exact recording identifier and verified transcript identifier from the export or job record. Confirm the opening file contains its fixture phrase. Matching date, minute, title or directory is not enough.
2. **Open folder:** The failed row can open its own recording folder without showing a transcript. Give the two actions distinct labels.
3. **Preview Trash:** Require one unambiguous matching record and scope the preview to its exact file. Use a dry run and compare each fixture file before and after. Disable the transcript action if ownership is missing, duplicated, or changed. The recording action, if supported, is separate.
4. **Check again before touching the file:** If a transcript is renamed, replaced or moved between preview and action, refresh and verify its identity again. A path can be reused for a different file. A failed ownership check must not fall back to a neighboring candidate.
5. **Afterwards:** Confirm only the expected fixture file was affected, and leave a visible reason when an action is blocked. A missing transcript is not itself proof that the recording is missing or unplayable.

[BMeet #61](https://github.com/baakhoff/bmeet/issues/61) reports a same- or neighboring-minute transcript mismatch affecting the app window and CLI. This checklist addresses that reported failure mode; it does not establish that the issue was reproduced or fixed. The examples are synthetic. Do not run another transcription just to repair a wrong file association.
