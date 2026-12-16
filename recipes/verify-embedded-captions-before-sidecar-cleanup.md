# Verify embedded captions before cleaning up sidecar files

A video download may leave an SRT, thumbnail and description next to the final file. A clean folder is useful, but playback with an SRT beside the video does not prove the captions are embedded. Test a copy first.

1. Identify the exact final asset and the files it was meant to deliver. Record the approved caption language and purpose, such as full captions or forced signs, and keep separately requested editable or archival files.
2. Copy only the final video into a scratch folder. Open it in the destination player without the external files, disable automatic subtitle fetching if available, and select the expected subtitle track. Check early and late known cues and at least one point where an alternate or forced track would differ. Where available, compare the embedded track inventory and cue coverage to the approved file; sampled playback alone does not prove full equivalence.
3. Toggle captions off and on. Text that stays visible with captions off may be baked into the pixels; that is not a selectable or editable subtitle track. If you cannot separate local embedded captions from cached or fetched subtitles, mark the result unverified.
4. Keep a recovery copy. If the SRT is a verified duplicate and is not itself a requested deliverable, move it to a reversible review folder and retest the original delivery path. Keep files with a different language or purpose, edited masters, and any thumbnail or description that a downstream workflow still needs. Do not bulk-delete on name alone.

| Isolated video observation | Decision |
| --- | --- |
| Expected track selectable; content and coverage verified | Quarantine a duplicate only if it has no separate purpose and can be restored. |
| Captions only work beside the SRT | Keep the SRT; investigate embedding or player support. |
| Text is visible but cannot be toggled | Not proof of an embedded subtitle stream; keep editable captions. |
| Another language, or only some cues have been checked | Keep the sidecar until the intended delivery is verified. |

[OpenTubeX #4432](https://github.com/OpenTubeX/OpenTubeX/issues/4432) reports residual files after a download. This is a static cleanup checklist, not an OpenTubeX reproduction or a claim that its outputs embed every sidecar.
