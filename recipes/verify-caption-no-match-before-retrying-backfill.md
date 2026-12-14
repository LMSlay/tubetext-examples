# Verify a caption no-match before retrying backfill

“Didn't find English captions” can mean no track matched your policy, or the check simply couldn't see the available tracks. Those outcomes should not trigger the same retry.

A media-library operator in [Pinchflat-NGX #475](https://github.com/TheBadFella/Pinchflat-NGX/issues/475) describes repeated prompts to backfill subtitles that don't appear to match their requirements. They want control per video while keeping previously saved captions. This is one reported workflow, not a test of the software or proof that a particular video has no captions.

## Make the result specific

- **Found a match:** Confirm the exact video, the actual language, and the source or track type. An auto-generated English track, an English translation, and an original English track can answer different requests. A fallback match is not a strict match.
- **Confirmed no match for this check:** You completed the authorized inventory and none of the available tracks met the recorded policy. Save the policy, source ID, visibility scope, and check time with this result.
- **Unknown:** A timeout, permission failure, incomplete list, or unrecognized track type prevented a decision. Do not cache this as “no captions.” For example, [YouTube's caption listing documentation](https://developers.google.com/youtube/data/reference/rest/v3/captions/list) distinguishes what can be listed under different access scopes. An accessible inventory isn't proof about drafts or tracks you cannot see.
- **Skipped by policy:** The operator turned off backfill for this item or excluded archived items. A skip is not a no-match result.

## Decide when to check again

Reuse a confirmed no-match only within a bounded review window and under the same source, preferences, and access scope. Recheck after the window or after a policy change when the item is still eligible. A manual check should not silently override an explicit disable. Treat timeouts as temporary failures; set a bounded retry or leave the result unknown. Preserve the original local caption file regardless of what the remote check returns.

**Invented example:** An authorized inventory shows only English automatic captions. If the rule requires original non-automatic English, save “no match for this policy,” not “no subtitles.” If the owner later allows automatic captions, check again. If the next request times out, don't delete the old file or automatically switch to paid transcription.

Static TubeText example. No library, caption API, or transcription service was run.
