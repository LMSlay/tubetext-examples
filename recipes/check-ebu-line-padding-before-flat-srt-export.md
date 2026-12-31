# Check EBU line padding before exporting flat SRT

A subtitle can preserve every word and timestamp but still wrap differently after conversion. Before rerunning speech recognition, check whether the source uses EBU-TT-D line padding.

## Identify the two different margins

[EBU Tech 3380 v1.0.1, p.21 and Annex D](https://tech.ebu.ch/files/live/sites/tech/files/shared/tech/tech3380v1_0_1.pdf#page=48) distinguishes region padding from `ebutts:linePadding`. The latter adds space at both inline ends of an individual rendered line, uses the neighboring background color, and consumes available line width. Unspecified line padding starts at zero. It is not an instruction to add spaces to the transcript.

[IMSC 1.2 §9.5.14](https://www.w3.org/TR/ttml-imsc1.2/#linePadding) also allows direct declarations on region, body, div, p and initial, besides style definitions. Resolve inheritance and apply the result at paragraphs; the EBU-TT-D declaration syntax is more restrictive (style definitions). Only cell units are supported for this property. Resolve referenced styles before comparing.

## Synthetic horizontal layout

Assume 1920 × 1080 root, 32 × 15 cell grid, a 600px region, and 30px region padding on each horizontal edge. By [TTML2 §7.2.1](https://www.w3.org/TR/ttml2/#parameter-attribute-cellResolution), a horizontal cell here is 60px (not the 72px vertical cell). Grid units do not imply that each character is one cell.

The usable region content width is 540px. The table uses a hypothetical measured glyph-run width of 510px, holding font and layout otherwise constant.

| Resolved line padding | Each inline end | Available for glyphs | 510px run fits? |
|---|---:|---:|---|
| 0c | 0px | 540px | yes |
| 0.25c | 15px | 510px | yes |
| 0.5c | 30px | 480px | no |

A div with the half-cell style can make its paragraphs inherit 0.5c. A paragraph explicitly referencing a zero-padding style can override this. If the 510px text has break opportunities and wrapping is enabled, it may need another line in the first case, but not in the second. No prediction of exact glyph positions or wrap location without the actual font, shaping, and viewport.

For centered text of measured width 360px, half-cell padding gives a 420px line area, versus 360px without padding. The region width is unchanged. An opaque adjacent text background extends with that padding; transparent background does not become opaque. This is different from IMSC's line-gap background behavior between successive lines.

## Preserve the source and check the target

1. Keep the original EBU-TT-D/IMSC asset, its style references, timing and cell grid.
2. Resolve the actual region and inherited padding for each paragraph; separately account for region margins.
3. Verify the target display with the same viewport, font and writing mode. A missing region or unknown font leaves the exact layout unresolved.
4. If delivering plain SRT, deliberately export the text and timing as a separate deliverable. Do not use leading/trailing spaces to emulate styled padding.
5. Compare the rendered source and destination. If exact layout is required, keep a supported styled format rather than accepting visually different SRT.

Both synthetic variants could flatten to the same cue:

```srt
1
00:00:02,000 --> 00:00:05,000
Check the delivery window.
```

That equality is not a visual-equivalence test. A reflow-only difference does not justify another paid transcription.

If the original audio has no usable captions and a new timed transcript is genuinely necessary, [TubeText Audio Transcription](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) documents timestamped transcription and SRT/VTT output for supported media. It is not a verified EBU-TT-D/IMSC styling converter. Retain the source when it already includes layout cues and check current pricing before any run.

This is a static worked example using invented measurements and wording, not a rendered player test or an Actor run.
