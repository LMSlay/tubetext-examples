# Audit Canvas caption coverage before buying remediation

A scan with no caption warnings is not a list of videos that passed review. Start with the videos learners can actually open, then match each one to a caption track on the current recording. That tells you which work needs a new transcript and which is a playback, access, or review problem.

At UVA, the [UDOIT scan](https://lts-help.its.virginia.edu/m/integrated-tools/l/1995977-how-do-i-use-udoit-to-identify-issues-with-video-and-audio-captions) covers supported embedded Kaltura and YouTube media, not items only in Media Gallery. That workflow calls for separate verification of Panopto and Canvas Studio. Check what your own deployment covers before interpreting a green result.

## Keep two lists

- **Media and tracks:** host, media ID, current recording revision, duration, needed locale, actual track ID and locale, source, review status, and time of review. An empty track, an old cut or a machine draft isn't verified coverage.
- **Course placements:** course and page/module, linked media revision, visibility, and playback result from an approved learner view. Two placements can reuse one reviewed track, but each placement still needs its own access and playback check.

## Decide what to do

| Observation | Next step |
| --- | --- |
| Reviewed track matches the exact cut and locale, and works in the learner player | Reuse it |
| Reviewed track exists, but the placement is blocked or plays another copy | Fix or verify the embed and access; don't order transcription yet |
| Scanner did not cover the host or track; language, revision or provenance is uncertain | Inspect directly; record unknown, not missing |
| Current draft exists, is nonempty and matches the required locale | Review against the current audio before replacing it |
| Missing or empty track confirmed in the host, and no reviewed file for this cut and locale | Check existing institutional services and permissions before ordering a draft |
| Placement is inactive | Track separately; follow your institution's retention and accommodation requirements |

For Canvas Studio, [Instructure's upload guide](https://community.instructure.com/en/en/kb/articles/660519-how-do-i-upload-a-caption-file-in-canvas-studio) supports SRT and VTT, one file per language, and says uploaded VTT can't be edited in Studio. Keep the original file separately, choose the actual locale rather than trusting the last selection, and recheck the exact embedded player after any approved update.

**Fictional example:** Courses A and B embed the same reviewed English track. A plays it correctly, B opens a restricted video. A third placement embeds a recut that still shows a CC button. Report one working placement, one access problem, and one revision that needs verification, not three caption orders.

If a draft is genuinely missing and your organization permits external processing, [TubeText Any Video Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) can return SRT for supported media; opt in with `includeSrt`. Do not make private course media public just to feed a URL. If external processing is not allowed, stay with the approved local or institutional route. This is a static audit checklist, not a live Canvas integration or an accessibility certification.
