# Group recurring camera views without changing the master timeline

A scene detector can find edits in a live-switched recording. It does not necessarily identify which earlier camera view has returned, and it cannot recover camera feeds that were never recorded in the exported master.

A [December 2026 Premiere community request](https://community.adobe.com/feature-requests-730/scene-edit-detection-moves-a-line-up-rather-than-just-cutting-in-the-same-line-1659454) describes this editing job: a multi-camera podcast is mixed to one file, then each recurring camera view needs similar reframing and color treatment. Having a list of cuts is only the first step.

## Build a shot review sheet

[TubeText Shot-by-Shot Video Analysis Pro](https://apify.com/tubetext/shot-by-shot-video-analysis) documents measured cut boundaries, framing, angle, camera movement and composition. Its [published output schema](https://apify.com/tubetext/shot-by-shot-video-analysis/output-schema) includes shot numbers and elapsed source seconds. The schema does not document a persistent per-shot camera identity, assignment confidence, or a native Premiere multi-track export. The README notes that short shots can be merged and slow transitions can be missed, so check the cut points before making editorial decisions.

For an authorized recorded video, make a separate working copy of the shot rows:

1. Retain the exact source file/version, shot number, start and end. The timecodes are relative to the analyzed media, not automatically the sequence's start timecode.
2. Add a reviewer-created view group only after checking representative frames in the original. Use framing and composition as clues, not identifiers. Match repeated background geometry, perspective and subject placement where observable.
3. Keep a separate unconfirmed group for crops, zooms, overlays, changed lighting or shots whose source cannot be determined. Different views may share the same framing, and a digital crop may create a different framing from the same source.
4. Do not move or delete edits for the sake of grouping. Only after review should an editor use labels or color groups in a duplicate sequence. Preserve the master audio, original edit positions and access to the unmodified source.

Premiere's [Scene Edit Detection documentation](https://helpx.adobe.com/premiere/desktop/edit-projects/change-clip-sequence/detect-edit-points-using-scene-edit-detection.html) documents cut points, subclips and markers; applying cuts may also split linked audio. Its [Custom Groups documentation](https://helpx.adobe.com/premiere/desktop/correct-color/manage-color-grades/using-custom-groups.html) describes grouped color operations on selected clips, a separate task from identifying repeated views.

## Fictional 18-second example

The group labels below are manually reviewed, illustrative annotations, not Actor output.

| Shot | Source interval | Framing | Visual evidence | Reviewed view |
|---|---|---|---|---|
| 1 | 0–4s | WS | Both speakers, centered desk | A |
| 2 | 4–8s | CU | Host, shelf in background | B |
| 3 | 8–11s | WS | Matching centered desk | A |
| 4 | 11–15s | CU | Guest, window in background | C |
| 5 | 15–18s | CU | Tight crop; origin not established | Unknown |

There are five shot intervals, three reviewed visual groups, and one unresolved shot. The two close-up views are not merged just because both are close-ups. Shots 1 and 3 belong to the same reviewed group even though they are not adjacent. The 18 seconds remain in the same order with no gaps or overlaps.

A reviewed camera-view table is useful for assigning consistent treatments. It is not proof of physical camera count, continuous isolated camera feeds, automatic track assembly, or a successful NLE import.

Before using a long podcast, check the Actor's currently documented duration limit (15 minutes by default, configurable up to 60 minutes at the time of writing). If the only need is actual scene cuts inside a local editing project, start with the editor's own scene detector. Use structured video analysis when descriptive review notes add value. No live tool run or editing application test is represented by this example.
