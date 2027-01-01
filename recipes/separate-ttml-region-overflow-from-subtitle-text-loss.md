# Separate TTML region overflow from subtitle text loss

A TTML caption can contain text that is only partly visible because the region clips its rendered marks. A flattened SRT can then show the whole sentence. That difference is not automatically an extra transcription or a timing error.

[TTML2 §10.2.32](https://www.w3.org/TR/ttml2/#style-attribute-overflow) defines the region-level `tts:overflow` choice. Its initial setting is `hidden`, it is not inherited, and clipping occurs outside the region extent rather than merely outside the inset content rectangle. With `visible`, the region itself does not clip overflowing marks; other rendering constraints can still apply. A processor without the requested overflow support falls back to hidden. The specification also describes the interaction with `tts:wrapOption`; inspect that setting before diagnosing missing words.

## A synthetic geometry fixture

Assume a 640 × 360 video, a region at x=100, y=200 with extent 300 × 80 and padding of 10 pixels on every edge. No border, transforms, other layers or additional clipping are assumed. Coordinates below are half-open, with the right/bottom edge excluded.

- Region border rectangle: x=[100,400), y=[200,280).
- Content rectangle: x=[110,390), y=[210,270).
- The cue is active from 2 to 5 seconds, irrespective of the overflow value.

The following rectangles are **assumed already-laid-out rendered marks**, not estimates of actual glyph widths. This fixture tests clipping arithmetic only.

| Mark | Original bounding rectangle | Portion inside content | Portion inside region |
| --- | --- | ---: | ---: |
| A | x=[120,180), y=[220,240) | 1,200 px² | 1,200 px² |
| B | x=[380,398), y=[220,240) | 200 px² | 360 px² |
| C | x=[385,425), y=[260,290) | 50 px² | 300 px² |

In hidden mode, the full bounds of B remain within the region even though some marks extend into its padding. C is clipped to x=[385,400), y=[260,280). Its bounding-rectangle area falls from 1,200 to 300 px² in this deliberately simple geometry. Clipping at the content boundary instead would leave only 50 px², an incorrect model of region overflow. With visible overflow and no other clip, C keeps all 1,200 px². These are geometric area calculations, not measured visible glyph ink or a real renderer result.

## Preserve timing and text separately

An illustrative TTML fragment is:

```xml
<region xml:id="caption"
  tts:origin="100px 200px" tts:extent="300px 80px"
  tts:padding="10px" tts:overflow="hidden"/>
<!-- Within a timed body/div: -->
<p region="caption" begin="2s" end="5s">
  Check the panel before continuing.
</p>
```

The fragment assumes the TTML namespaces and root extent are defined elsewhere. Actual wraps and mark bounds depend on the resolved styles, font, language and processor; the rectangle fixture above is not a prediction for this sentence.

If the target SRT is an accessibility or reading copy, the intended flat cue could be:

```srt
1
00:00:02,000 --> 00:00:05,000
Check the panel before continuing.
```

The text and the 3-second active duration have been preserved; the presentation geometry has not. If the deliverable must reproduce the original visual clipping, preserve the TTML source and use a conformant renderer for visual QA. Do not remove words based on an assumed bounding rectangle; the source sentence and a clipped screenshot are different evidence.

## Troubleshooting checklist

1. Preserve the authorized original TTML, its resolved styles and timebase. Check that the cue is really active at the playback time.
2. Identify the region and distinguish content inset from region extent. Check explicit `overflow`, padding, border and wrap settings; unsupported presentation features can affect the result.
3. Compare source text, rendered playback and the flat export. If the text is absent from the source, geometry alone cannot recover it. If text exists but is visually clipped, do not treat that as missing transcription.
4. Verify the intended output as a reading copy or visual reproduction. Record layout losses instead of silently claiming visual parity.

[TubeText's YouTube transcript workflow](https://apify.com/tubetext/youtube-transcript-fast) can supply supported text and timing outputs from authorized sources; an SRT/timecode export does not establish original TTML geometry or visual fidelity. Prefer native captions when they already contain the needed text. No live Actor, TTML renderer, video or platform account was run for this guide.
