# Caption QA: distinguish frame-rate conversion from speed conform

A change from 23.976 fps to 25 fps does not tell you whether to retime a subtitle. The same input/output frame rates can represent two different edits: keeping elapsed media time by changing frame sampling, or keeping every original frame while playing those frames faster. The latter changes duration. This worksheet uses only invented timestamps, not media.

For a localized speed change, see [the one-section timing map](caption-time-map-for-one-speed-ramped-section.md); for playback-rate controls without a new export, see [stable podcast transcript offsets](keep-podcast-transcript-offsets-stable-at-variable-speed.md). This page addresses the different question of whether a frame-rate change actually changes the exported media clock.

## Evidence for the distinction

[Adobe's mixed frame rate guidance](https://helpx.adobe.com/ph_fil/premiere-pro/how-to/mixed-frame-rates.html) distinguishes conforming footage to a sequence while maintaining speed from changing clip interpretation to change speed. Its [clip interpretation instructions](https://helpx.adobe.com/premiere/desktop/edit-projects/modify-clip-properties/change-the-frame-rate-of-a-clip.html) give a 24-to-48 fps example where clip length is halved and audio is affected. The [FFmpeg fps filter documentation](https://www.ffmpeg.org/ffmpeg-filters.html#fps-1) describes creating a constant-rate output through frame duplication or dropping. Confirm the actual operation before applying any ratio.

A [December 1, 2026 Subtitle Edit issue](https://github.com/SubtitleEdit/subtitleedit/issues/17332) describes timing trouble between releases with different frame rates and cuts. The issue was closed December 6, but that does not verify that every reported alignment problem was fixed. Subtitle conformance and QC are established tasks: a [MUBI job posting](https://www.independentcinemaoffice.org.uk/jobs/subtitle-director/) lists caption conversion, retiming and quality control, with a salary range of £35,000–£45,000; this is not proof of a hire or of a payment for a particular software tool.

## Start with source and destination clocks

The [TubeText YouTube transcript tool](https://apify.com/tubetext/youtube-transcript-fast) documents source-media transcript segments and SRT output. These are timestamps on the supplied source version, not an edit decision list, exact source/display frame rate, or a destination caption timing guarantee. Use only media and caption files that you are allowed to process and adapt; prefer an authorized final export if it already has the intended timing.

Record the source and destination asset versions, rational rates (rather than rounded labels), first presentation timestamp, whether frames were dropped/duplicated or reinterpreted, audio timing and any edit points. If start origins differ, subtract source origin and add destination origin. Confirm landmarks using the actual approved source and export.

For a uniform frame-for-frame speed conform, where audio and picture are verified to follow the same transformation:

```
t_dest = dest_origin + (t_src - src_origin) * fps_src / fps_dest
```

For time-preserving conversion, retain media seconds after origin alignment; frame-index alignment may need a separate quantization policy. Both start and end timestamps need verification, not just the start.

## Hypothetical 23.976 to 25 fps example

Take the source rate as exactly 24000/1001. Under frame-for-frame interpretation, the time multiplier is 960/1001. Under time-preserving conversion, the multiplier is 1.

| Source cue start | Time preserved | Frame-for-frame speed conform (rounded ms) |
|---:|---:|---:|
| 10 s | 10.000 | 9.590 |
| 600 s | 600.000 | 575.425 |
| 3,600 s | 3,600.000 | 3,452.547 |

Blindly scaling an unchanged one-hour track would move the last cue about 147.453 s early. Blindly leaving the speed-conformed subtitle unchanged would make it late by the same amount. If a cue lasts 2 seconds, a genuine speed conform makes its duration about 1.918 seconds. Review reading speed again for the intended delivery standard.

## Acceptance checklist

1. Verify the actual operation, not just both rate labels. A player playback-rate UI is not an exported speed change.
2. Compare recognizable, permitted timing landmarks near the beginning, middle and end. If their residuals change sharply at a cut, a global ratio is insufficient. A matching end duration alone cannot establish matching intermediate events.
3. Keep variable-frame-rate media on its actual presentation timeline; a nominal average fps is not a frame-for-frame mapping. Audio-only tempo changes also require independent audio checks.
4. Represent real trims, black inserts, content differences and nonuniform speed edits explicitly. With no verified mapping, obtain the approved final subtitle or align the authorized final export; do not invent missing content.
5. Round at the final delivery step, not repeatedly across intermediate conversions. Check cue ordering, positive duration, shot/audio alignment and readability against the actual delivery specification.
6. If incoming captions already reference the destination export, do not apply another transform.

All example timings are synthetic arithmetic. No source clip, protected media, caption track, live editor project, or Actor run was used. This is a QA method, not an implemented video editing or subtitle retiming feature.
