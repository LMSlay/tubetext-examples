# Triage caption recognition failure before handing off an external SRT

An editor's speech recognition error is not evidence that the recording contains no speech. Before spending time or money regenerating captions, establish whether the issue is tied to a particular audio track, a recognition operation, or access to a service.

A [CapCut support discussion](https://www.reddit.com/r/CapCut/comments/1yknh0s/capcut_captions_are_not_working_is_just_me/) describes a paying Pro user who tried multiple clips and versions without fixing recognition. Another participant reported losing drafts after clearing application data. These are users' reports, not a confirmed common root cause. CapCut's [caption troubleshooting help](https://www.capcut.com/help/auto-captions) describes audio quality, network and settings checks.

## Preserve the project and isolate the problem

- Back up the edit, approved media, existing subtitles and project before changing installations or clearing data. Record the editor version and exact error.
- Play the actual selected audio track. Check that it contains intelligible speech in the selected recognition language at the expected points. Do not infer silence from a failed processing operation.
- In a separate test project, compare a short, independently verified speech-only control you own against a short excerpt of the intended cut. If both fail, the source is not isolated as the cause. If the control passes and the intended clip fails, inspect the clip's audio selection, encoding and language. Neither test alone identifies a service-side root cause.
- If the service explicitly restricts account access, contact its support or use an authorized workflow that is available to you. Do not circumvent access controls. An external subtitle file will not restore account access.

## Use external captions only for the same authorized cut

If the media's rights, confidentiality and upload permissions permit processing elsewhere, [TubeText's audio/video transcription Actor](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) accepts direct media links and can request SRT output with `includeSrt: true`. This setting is off by default. The published per-item duration cap defaults to 180 minutes, configurable within the documented range. Check the [current pricing](https://apify.com/tubetext/any-video-podcast-transcript/pricing) and actual run receipts before retrying; billed minutes are rounded up per started minute. Do not upload client media without the required permission.

Record the cut ID, exact duration, audio track, language and source version externally. The [output schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) distinguishes successful content from skipped/failed items and no-speech results. If status says no speech but you independently hear words on the intended track, flag it for review. Do not count a missing SRT as import-ready.

| Synthetic case | Control | Intended edit | Independent speech check | External result | Next step |
|---|---|---|---|---|---|
| A | fails | fails | audible | not run | Recognition/access cause unknown |
| B | passes | fails | audible | not run | Inspect selected source track |
| C | passes | fails | verified no speech | no_speech | Record silence; no fabricated captions |
| D | passes | fails | audible | no_speech | Contradiction: review, do not assume silence |
| E | passes | fails | audible | skipped | Not delivered; inspect stated reason |
| F | passes | fails | audible | ok, no SRT | Not import-ready |
| G | passes | fails | audible | ok, SRT present | Candidate for subtitle QC |
| H | passes | account blocked | audible | not run | Account support, not an access workaround |

## Before import

Use the matching edit revision and time origin. Review SRT syntax, non-negative cue times, start before end, cues within the cut duration, and representative words and timings against the actual speech. Preserve the generated and reviewed versions separately. If cuts or track alignment changed, verify the timing again instead of assuming it still matches.

CapCut's [subtitle import instructions](https://www.capcut.com/help/how-to-import-subtitles) describe external subtitle import on Desktop and Web; direct file import on Mobile is not supported in the documented version. Check the applicable editor and account before relying on this path. If import is unavailable, preserving the approved SRT and project for delivery is still a useful result; it is not a completed editor handoff.

This is a synthetic troubleshooting checklist, not a live CapCut or Actor run. TubeText produces transcription data, not CapCut account diagnostics, project repair, automated editor import, or a guarantee of recognition accuracy.
