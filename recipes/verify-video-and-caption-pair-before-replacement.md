# Verify the video and caption pair before replacing a release

A successful video render is not a successful captioned release. An MP4 and an SRT can share a filename stem, still open normally, and come from different edits.

[Vodsmith issue #4](https://github.com/hammackj/vodsmith/issues/4) documents this in a disposable project: a late remux failure left the previous MP4 untouched but replaced its SRT. The [change merged on December 14](https://github.com/hammackj/vodsmith/pull/14) waits for the render before writing captions. Its [caption failure branch](https://github.com/hammackj/vodsmith/blob/af095e162ee285496ef58014aa386e17dca567d3/crates/vodsmith-app/src/export_steps.rs#L139-L148) still illustrates why the two outputs need separate checks: a successful render can be followed by a caption-write warning. Neither observation implies a problem in TubeText or in every editor.

## Before replacing anything

1. Keep the currently approved pair available. Export the next MP4 and its required SRT into a separate, private revision or attempt. Capture the cut identifier, export range and clock, caption language/role and artifact identifiers or checksums in a release record.
2. Confirm that **both** outputs succeeded and came from that same cut and range. In a preview of the intended delivery player, load the new caption track, check that it can actually be selected and compare cues near the start and end, especially around anything the edit moved or removed. A transcript or matching basename does not do this check for you.
3. Make the pair visible together. Where the destination supports it, publish a single reference to the verified immutable pair, switching only if the approved previous reference is still current. Readers should resolve that reference once for both assets. Two successive renames do not make one transaction. If the destination cannot safely switch the pair, keep the old release visible and deliver the verified new pair as a separate version for an explicit handoff.
4. Confirm the actual destination points to the expected revision and still exposes the intended caption track to the authorized audience. Do not widen access to make the preview work.

## What should happen on failure?

| Case | Expected outcome |
| --- | --- |
| Render fails late or an attempt is canceled before release | The previous complete pair stays available. |
| Video succeeds but the SRT is missing, fails to save, or belongs to another cut | Do not promote. Diagnose or regenerate only the affected artifact from the approved edit. |
| Another approved attempt publishes first | Do not overwrite it with a stale retry. Recheck the active revision. |
| Both artifacts pass and the reference switch succeeds | Readers get the verified new pair; retain the previous revision where allowed. |

If a release is already mixed, identify and reselect the known-matching approved pair through the authorized release process. Do not guess from filenames or kick off a second transcription just because the sidecar is wrong. A deliberate video-only release is a separate decision; it should not silently carry old captions.

TubeText can supply transcript or subtitle inputs where the selected tool supports them. Check the final edit and actual delivery player separately; a successful export or a local mock does not prove a live destination switches both assets together.
