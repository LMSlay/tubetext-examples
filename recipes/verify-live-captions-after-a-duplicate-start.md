# Verify live captions after a duplicate start request

An attendee who starts captions should see whether captions are starting, active, or unavailable. A second click while waiting shouldn't stop an active transcription or quietly create a second one.

[Jitsi Meet issue #18762](https://github.com/jitsi/jitsi-meet/issues/18762) reports that a second Start Closed Captions click in version 2.0.11509 caused an error and the transcriber left. The reporter describes no clear visual confirmation of the first click. This guide does not reproduce that deployment, diagnose Jitsi internals, or claim the issue occurs on the hosted service.

## Check both the viewer and the session

1. Use an authorized test room or synthetic event log. Record the room, caption-session scope, status changes, and the first and last expected cues. If two users share captions, distinguish their viewer controls from the shared transcriber.
2. Start once and check for a visible pending state. Retry before the first response, after it, and from a second viewer. An accepted duplicate should still point to the same active session and leave its cues flowing. A spinner, disabled button, or success message alone does not prove this.
3. Simulate a lost response. Reconcile session state before starting again. If the first request succeeded, reuse its session; if no session started and the failure is confirmed, let the authorized user retry. A genuine, explicit Stop is a different intent from duplicate Start.
4. Compare what the attendee receives with session events. Check missing or duplicated cues around the second click, and if the provider bills by session or minute, verify usage separately. Do not infer billing from a button click or from the count of UI events. Leave billing unverified if there is no usage record.
5. If the transcriber actually left, mark any uncaptioned interval as a gap. Recover only from an authorized recording that covers it; do not silently imply the live captions included that interval.

## Synthetic check matrix

These fixtures describe expected decisions. No room, vendor runtime, or billing system was exercised for this guide.

| Scenario | Expected result |
| --- | --- |
| First Start is pending; attendee clicks again | Keep one pending request and show its state |
| Same attendee sends another Start after captions are active | Preserve session identity and cue flow |
| Second attendee starts shared captions already active in the room | Attach their view without starting a second shared session |
| First response is lost but the transcriber is active | Reconcile and reuse the active session |
| The first attempt failed and no session remains | Show failure and allow an explicit retry |
| The attendee hides their own captions | Do not stop the shared capture |
| An authorized operator explicitly stops capture | Stop once and confirm the end state |
| A delayed Start arrives after that operator stops it | Do not reopen from the stale request |
| Different test rooms start independently | Keep room scopes separate |
| UI says active, but an expected cue is missing | Hold delivery and identify the missing interval |
| Two usage records cover the same session minute | Reconcile record identity before claiming a double charge |
| The provider exposes no usage records | Mark billing unknown, even if continuity passes |

For a release check, keep the sanitized session timeline, viewer screenshot, and cue interval together. Record any billing evidence separately. The acceptance test is uninterrupted delivery through a duplicate request, not just the absence of an error toast.
