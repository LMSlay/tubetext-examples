# Deliver trimmed video selects without losing source identity

A video editor may be asked to hand over individually graded clips, with stabilization or other effects applied, for a client's reuse library. A [December 2026 Premiere discussion](https://www.reddit.com/r/premiere/comments/1yl3lue/batch_export_multiple_trimmed_clips_on_timeline/) illustrates the problem at roughly 200 clips: manually creating separate sequences is burdensome, while identical original filenames need meaningful names. This recipe is a delivery preflight, not a Premiere extension or a render service.

[Adobe's Render and Replace documentation](https://helpx.adobe.com/vn_vi/premiere/desktop/render-and-export/render-sequences-for-playback/render-and-replace-media-in-a-sequence.html) describes baking non-intrinsic clip effects with an option, but also lists exclusions including transitions and time remapping. [Media Encoder queue instructions](https://helpx.adobe.com/premiere/desktop/render-and-export/export-files/export-directly-to-adobe-media-encoder.html) describe batch output. Neither a queue entry nor a filename guarantees that the file matches the approved timeline selection, codec or effects.

## Establish the handoff contract first

Export from your own or authorized project. Record the source asset ID (not just its display filename), selected start and end, sequence/revision, exact timebase, intended destination filename, requested codec and required effect checks. Use project-stable opaque IDs rather than private absolute paths when sharing a manifest with a reviewer. Store source and sequence timecodes separately; time-remapped clips require explicit mapping rather than simply subtracting source endpoints.

For example, all times below are fictional seconds on a normal-speed clip. The camera labels stand in for opaque source identifiers. At frame-level precision, use frame indices and frame-rate/timebase rather than rounded seconds.

| Selection | Source label | Source range [in,out) | Destination | Grade required | Stabilization required |
|---|---|---|---|---|---|
| S1 | CAM_A/CLIP01.mov | 10–18 | CLIP01__A__001.mp4 | yes | yes |
| S2 | CAM_A/CLIP01.mov | 30–35 | CLIP01__A__002.mp4 | yes | no |
| S3 | CAM_B/CLIP01.mov | 12–16 | CLIP01__B__001.mp4 | yes | no |
| S4 | CAM_A/CLIP02.mov | 3–9 | CLIP02__A__001.mp4 | yes | yes |

Using only the source basename would produce three files called CLIP01. Preserve the human-readable prefix if requested, but add stable source/selection suffixes and preflight destination names case-insensitively. Do not overwrite a previously delivered revision.

## Validate the rendered files individually

For each destination, confirm file existence, selection identity, actual duration and codec, independently play the first/last moments, and compare grade and stabilization against the approved selection. Codec checks alone are not visual verification. Record proof of the effects in the actual exported asset.

| File / selection | Actual seconds | Codec | Grade check | Stabilization check | Delivery |
|---|---:|---|---|---|---|
| CLIP01__A__001.mp4 / S1 | 8 | H.264 | verified | verified | approved |
| CLIP01__A__002.mp4 / S2 | 5 | H.264 | verified | not requested | approved |
| CLIP01__B__001.mp4 / S3 | 4 | H.264 | unknown | not requested | hold |
| S4 | — | — | — | — | missing |

These are synthetic results. Only two of four planned selections are approved. Three files exist, but one still needs visual review. A retry for the missing file should keep the same selection identity and never overwrite other clips.

## Where structured video analysis fits

TubeText's [Shot-by-Shot Video Analysis](https://apify.com/tubetext/shot-by-shot-video-analysis/output-schema) exposes measured shot start/end and descriptive metadata for permitted public media. Those timestamps can help a human describe what happens in a finished reference or approved clip. They are not source-file identities, NLE timeline selection boundaries, color grades or render instructions. Do not derive an export plan from automatic shot cuts or assume the service applies effects. Use your editor and independent file validation to produce actual deliverables.

This static example uses invented clips and checks: no render, Actor call, editor automation, or paid execution. TubeText Labs maintains the linked paid analysis Actor; its current pricing and schema are on the Store.
