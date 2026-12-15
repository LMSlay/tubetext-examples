# Verify a mobile transcript result after reopening the app

A progress spinner disappearing is not a successful transcription. Success means the result is committed and the user can retrieve it again. If the view resets or the connection drops, check the original job before telling the user to submit the file a second time.

[Voz Dictate issue #1](https://github.com/beamzer/voz-dictate/issues/1) reports an interview file on iOS appearing to process before returning to the start screen without a visible error or transcript. The reporter says the same test on a Mac and simple dictation worked. The report does not establish whether the original job finished or why the view reset, and this guide does not reproduce it.

## Test the job and the result separately

1. Use an approved fixture recording with a known phrase and sufficient duration to background the app. Record the media identity, account scope, submission receipt or job ID, and result format. Rules for a short microphone test and an imported file may differ, so verify the file path explicitly.
2. Start one job. Test reopening while it's uploading or processing, after completion, and after a terminal failure. Record the state before and after each transition. If there is no receipt yet, reconcile submission state rather than silently sending the file again.
3. On reported success, open the artifact through the normal result view and read the known phrase. Then reopen the app and retrieve the same artifact through its supported history or recovery path. A completed backend status with no downloadable artifact is a result-access problem, not automatically a reason to re-transcribe.
4. Keep status clear. Show pending when the same job is still active; show a retryable result-access problem when the job is complete but download is unavailable; show terminal failure only when supported by evidence. An unknown state is not proof of failure. Do not reveal another account's job, transcript, or file when sharing or restoring a device.
5. Retain an authorized original only according to consent and retention controls. For a confirmed failed job, offer an explicit retry and explain any new charge before submission. When the original succeeded, retrieve it without starting another job. Verify cost separately from the number of taps or progress views.

## Synthetic acceptance cases

These cases are decision checks, not device tests or live transcription.

| Fixture | Expected result |
| --- | --- |
| App is reopened while the original job is processing | Restore the same job and pending status |
| Progress view disappeared and no receipt is visible | Reconcile whether submission happened; do not start a second job |
| Successful job returns a readable artifact on reopen | Show result with the original job ID |
| Completed state has no visible artifact in the list | Diagnose result visibility before any retry |
| Artifact download fails temporarily after success | Retry access, not transcription |
| App switches to a different account before restore | Do not reveal the previous account's result |
| Job reaches a confirmed terminal failure | Show failure and offer authorized retry |
| Outcome stays unknown while offline | Show unknown or last confirmed state; no automatic new submission |
| Retry is authorized, but the original input is no longer retained | Ask for the original file rather than use another recording |
| Same upload button tapped twice while pending | Reconcile equivalent requests; no duplicate job |
| Successful short dictation but imported file still fails | Keep file-transcription failure open |
| UI displays a result but opens an artifact from another file revision | Hold success and verify artifact identity |

Record the media revision, job ID, observed app state, artifact check, and submission count. Mark the device/version and actual test coverage explicitly before claiming compatibility.
