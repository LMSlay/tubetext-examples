# Attach migrated caption files by media ID, not by filename

Two recordings can both be called `session.mp4`. If an archive import finds one matching `session.en.vtt` by name, it can attach the wrong speaker's words to a perfectly playable video. Keep an explicit source relationship before you rename, move, or deduplicate files.

1. In the source export, record the original media ID, stable caption asset ID, language, role (for example, captions vs. downloadable transcript), and the approved revision if known. Preserve source and destination IDs in a separate mapping. A title, basename or file checksum is not proof of that relationship.
2. Attach only when the source media ID resolves to exactly one destination item. If one caption slot has several candidates and you cannot tell which is approved, hold them for review. Missing media IDs, unknown language/role and ambiguous destination mappings are exceptions, not opportunities to guess.
3. On the destination, open the caption track from the video itself. Verify the language/role and seek to a distinctive cue. A downloadable text file and a switchable caption overlay are different deliveries. For IIIF, see [the caption-file recipe](https://iiif.io/api/cookbook/recipe/0219-using-caption-file/): verify that the supplementing annotation targets the intended Canvas and check playback in your actual viewer.

## Synthetic migration audit

Both source items have the basename `session.mp4`. This example assumes one approved file per media/language/role slot; if your system legitimately supports several variants, add an explicit variant ID before choosing a winner.

| Source media ID | Language | Candidate | Decision |
| --- | --- | --- | --- |
| M-101 | en | en-a.vtt | Review: another EN caption references M-101 |
| M-202 | en | en-b.vtt | Attach to M-202's destination |
| Not recorded | en | en-orphan.vtt | Unresolved: no media relationship |
| M-101 | en | en-review.vtt | Review: no approved revision recorded |
| M-101 | zh | zh-a.vtt | Attach separately to M-101's destination |

Report **attached and spot-checked**, **held for review**, and **unmapped** separately. If a rerun sees the same caption asset and revision already attached to the same destination, don't create a duplicate. Reuse approved captions; resolve missing associations before deciding whether a genuinely missing track needs transcription.

The example uses invented IDs and filenames. It is not a live migration, media playback test, or claim about any collection's contents.
