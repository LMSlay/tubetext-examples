# Check native caption coverage across course-player routes

A lecture can show translated captions while a lab in the same course shows only the original language. Check three things separately: **whether the video has a native track**, **whether the translation tool starts in that player**, and **whether the selected translation follows the current clip**. A missing button alone is not a reason to create a new transcript.

## Check each route and active video

Start with a course and media you are allowed to view. Use the native player controls, then test the translation control. When a step in the same page replaces its video without changing the URL, repeat the check against the new clip.

| Case | What to check | What to do next |
| --- | --- | --- |
| Lecture with working translation | Play a native cue, turn on the desired target language, then seek and see if the translated cue follows. | Keep this as a control, not proof that other routes work. |
| Lab or embedded player has native cues, but no translation button | Confirm the active clip and that the player's own captions work. Record the route type and tool version. | Check whether the translation tool supports this player or route before paying to transcribe again. |
| Translation button appears but shows the previous clip's line | On the same URL, switch clips and compare the opening and a later cue with current audio. | Treat mismatched output as unverified. Don't reuse a result just because the track label or page URL matches. |
| No usable native cue is visible | Check the player's language and caption controls on the current clip. | Record what is missing. Consider a permitted alternate source or an authorized transcription only after checking access, format, and cost. |

Where the course allows it, use its approved timed caption export or native language option as a fallback. Don't widen access or copy a restricted video just to confirm the cause. If you share an issue report, use route type, tool version, and observations, not private course material or credentials.

[Read Frog #2750](https://github.com/mengxi-ream/read-frog/issues/2750) describes an example where native English captions worked in a Coursera lab, but the extension's translation button was absent. In the [pinned route parser](https://github.com/mengxi-ream/read-frog/blob/102a84327f471d2c2d65aead3ae96591f058dab2/src/utils/subtitles/video-id/coursera.ts#L1-L18), the recognized path is the lecture route. The [player polling check](https://github.com/mengxi-ream/read-frog/blob/102a84327f471d2c2d65aead3ae96591f058dab2/src/entrypoints/subtitles.content/poll-player-subtitles.ts#L49-L73) exits when it has no video ID, before mounting controls. That explains a route-specific failure mode in this revision; it doesn't establish universal Coursera coverage or a translation service outage.
