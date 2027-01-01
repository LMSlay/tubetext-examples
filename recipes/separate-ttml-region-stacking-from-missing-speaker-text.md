# When overlapping TTML regions hide a speaker without losing the words

A transcription can contain both speakers while playback shows only one. Before spending money regenerating an already-complete transcript, separate the source wording, its active time, and the layout of the presentation.

## Check the delivery profile first

In general TTML2, `tts:zIndex` controls the stacking of region areas. It applies to regions, is not inherited, and defaults to `auto`. For equal supported integer values, the region later in document postorder is painted in front wherever the areas overlap. A processor may approximate an unsupported value. See [TTML2 §10.2.52](https://www.w3.org/TR/ttml2/#style-attribute-zIndex).

However, the [IMSC 1.2 dimensions and position constraints](https://www.w3.org/TR/ttml-imsc1.2/#dimensions-and-position) forbid simultaneous presented regions that overlap. In that profile, stacking does not repair an invalid overlapping layout. First identify your actual delivery profile; do not use full-TTML2 examples as IMSC conformance tests.

## Worked geometry and time fixture

Assume a 1,000 × 600 pixel canvas and two already-resolved, fully opaque rectangular regions. Coordinates and time intervals below are half-open. This is an invented geometry exercise, not a screenshot or a test of a renderer.

| Region | Bounds (x1, y1, x2, y2) | Active interval | z-index | Text |
| --- | --- | --- | ---: | --- |
| A | 100, 300, 400, 380 | 2–5 s | 1 | Please check the timer. |
| B | 250, 340, 550, 420 | 3–6 s | 2 | It is already running. |

Each region covers 24,000 px². Between 3 and 5 seconds both are active; their intersection is `[250,400) × [340,380)`, or 6,000 px². In that two-second interval B is drawn in front in this general-TTML2 fixture. If the z-indices are changed to 3 and 2, A is in front instead. Equal z-indices of 2 put B in front if B's region is later in document postorder.

At 2 s only A is active; at 4 s both; at 5 s only B; at 6 s neither. The 6,000 px² is an intersection of region rectangles, not the amount of missing glyph ink. Background transparency, the actual glyph positions, other layers and processor support can change visibility. Neither stacking change deletes either source sentence or changes its active duration.

For a nonoverlapping layout, move B to `[420,720) × [300,380)`; it no longer intersects A. That addresses the overlap condition for these two displayed regions, but does not certify complete IMSC conformance. Sequential intervals 2–3 and 3–5 avoid simultaneous activity, but changing timing merely to remove overlap can misrepresent dialogue; prefer fixing geometry when speech really overlaps.

## Source text and visual delivery are different deliverables

A conceptual general-TTML2 fragment (namespace, root extent, style context and enclosing elements omitted):

```xml
<region xml:id="speakerA" tts:origin="100px 300px"
  tts:extent="300px 80px" tts:zIndex="1" tts:backgroundColor="black"/>
<region xml:id="speakerB" tts:origin="250px 340px"
  tts:extent="300px 80px" tts:zIndex="2" tts:backgroundColor="black"/>
<!-- In the timed body -->
<p region="speakerA" begin="2s" end="5s">Please check the timer.</p>
<p region="speakerB" begin="3s" end="6s">It is already running.</p>
```

An accessibility reading copy can retain both timed source records and explicitly label speakers when they are known. A flat SRT or transcript does not describe this region paint order, and players differ in handling simultaneous cues. If fidelity matters, keep the original TTML and inspect the actual target player at the overlap interval. Do not infer speaker identity from stacking.

## Review checklist

1. Verify the original authorized source, delivery profile, timebase and resolved region styles.
2. Confirm both source sentences exist, and compare their actual simultaneous interval.
3. Compare region bounds, stacking, backgrounds and glyph visibility. For IMSC, correct any invalid overlap rather than relying on stacking.
4. Keep original source and output timings; report layout loss separately. If the sentence is absent from the source, this check cannot recreate it.
5. Compare several real playback frames in the intended player before approving the visual deliverable.

[TubeText's YouTube transcript workflow](https://apify.com/tubetext/youtube-transcript-fast) can provide supported text and timing outputs for authorized sources. It does not establish original TTML layout, region z-order, or renderer conformance. Prefer existing captions when they already contain the needed words. The examples above were checked as static rectangle, interval and stacking arithmetic (15 assertions); no live Actor, media player or TTML renderer was executed.
