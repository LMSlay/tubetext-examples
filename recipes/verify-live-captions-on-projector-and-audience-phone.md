# Check live captions on the projector and audience phones

A caption window that works on the presenter's laptop may not be visible over full-screen slides. Separately, a QR code that opens on a phone doesn't prove the attendee can see the correct live captions.

[LinTO Studio issue #438](https://github.com/linto-ai/linto-studio/issues/438) records requests for both after a live translation test. Its browser-only demo did not establish that the caption window stays visible over full-screen slides on the actual presentation setup. [Chrome's Document Picture-in-Picture guide](https://developer.chrome.com/docs/web-platform/document-picture-in-picture) describes a detached window tied to its opening page; check the actual browser, presentation app and display arrangement rather than assuming any popup will stay visible.

## Rehearse both viewing paths

1. **Check the projected image.** Use the planned full-screen slide or PDF mode and inspect the audience-facing output, not just the presenter's preview. Speak two harmless test phrases far enough apart to check that captions keep updating when the main caption page is obscured. Confirm readable size, language, and that no private notes or controls appear. If you use multiple screens, confirm which screen shows private notes and which the audience sees.
2. **Check an attendee's phone.** Use a rehearsal session and the audience permissions the organizer approved. Open the QR destination as an intended attendee, not as the organizer. Confirm the exact session and language, the arrival of a late phrase, and what happens when the phone briefly disconnects. Verify that an unapproved viewer is blocked if the session is meant to be restricted.
3. **Check how it ends.** Close the detached caption window, stop the rehearsal, and check that the audience view behaves as expected. Verify link expiry or revoke behavior if supported. Decide ahead of time whether an approved separate caption display can serve as a fallback.
4. **Keep access separate from the QR.** A QR code is a way to reach an address, not a permission check. Don't turn a restricted session public just to generate a link. If the product can't share at the required access level, skip that phone link and use the approved fallback.

| Observation | Result |
| --- | --- |
| Laptop preview works, projector doesn't show the banner | Projection unverified; use a tested display arrangement. |
| Phone opens a page but has the wrong session or language | Phone path failed; verify routing and language before sharing. |
| Phone shows the correct first line but stops on reconnect | Continuity unverified; troubleshoot without expanding access. |
| Projector and intended phones work under approved permissions | Both paths passed this rehearsal, not every device or future event. |

This is a delivery rehearsal, not a claim that a recorded subtitle export or TubeText transcription provides a live captions service.
