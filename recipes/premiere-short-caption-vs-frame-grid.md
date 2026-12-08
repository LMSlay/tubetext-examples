# A caption can have valid timestamps and still vanish after frame rounding

If a very short subtitle disappears in a Premiere export, compare the source timing, its duration on the sequence, and what's in the exported video or sidecar. Don't start by retranscribing clear audio. Frame rounding is one possible cause; a disabled caption track, export mode, style or graphics layer can produce a similar symptom.

## Make a short control and a longer control

This is an invented example at **30 frames per second**, not a test of Premiere's rounding algorithm. If a converter snaps both boundaries to the nearest frame independently:

| Millisecond boundaries | Frame indices | Duration after rounding |
| --- | --- | --- |
| 1005 → 1010 | 30 → 30 | 0 frames |
| 1010 → 1110 | 30 → 33 | 3 frames |
| 1010 → 1510 | 30 → 45 | 15 frames |

A source caption with distinct start and end times can collapse at a frame boundary. Three frames is still only about 100 ms. A caption might technically display yet flash by unreadably. Compare against the longer control using the same font, track and export settings. Use the sequence frame rate; the source clip and export need not use the same rate.

1. Open the timed source and confirm the two cue bounds are separate. If your editor generated one graphic per word, inspect a graphic's real in/out points as well as the upstream cue. A phrase-level subtitle doesn't supply verified timings for every word.
2. Scrub the sequence one frame at a time near the missing cue. If the source timing collapsed at conversion, decide on a readable duration, then adjust or combine with an adjacent word without overlapping unrelated dialogue. [Adobe's caption tool](https://helpx.adobe.com/premiere/desktop/add-text-images/insert-captions/create-captions.html) exposes duration and gap controls.
3. Export a small range around both controls. [Adobe distinguishes](https://helpx.adobe.com/in/premiere/desktop/render-and-export/export-files/overview-of-export-settings.html) burn-in from a separate caption sidecar. If the longer control is visible on the timeline but absent from the final video, check export and playback before changing the transcript.

For supported YouTube videos you have permission to process, [TubeText documents optional SRT](https://apify.com/tubetext/youtube-transcript-fast/input-schema). It is a timing reference, not a guarantee that Premiere rendered word graphics. This TubeText-maintained fixture checks arithmetic only. No live Premiere export, private media or Actor run was used.
