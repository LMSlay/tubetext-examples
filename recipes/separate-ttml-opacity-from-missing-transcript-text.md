# Separate TTML opacity from missing transcript text

A source caption can contain words that are transparent on screen. Before calling a subtitle-to-text export incomplete, check whether the user's deliverable is a **text record** or a **visual reproduction**.

## What is distinct

In [TTML2 §10.2.30](https://www.w3.org/TR/ttml2/#style-attribute-opacity), opacity controls painting, not the presence of text in the source. Its initial value is 1; the property is not inherited. A region can scale the opacity of its rendered content after content-level opacity is applied. This is not the same as copying the region's property value into every span. TTML allows both discrete changes and continuous animation of opacity.

[TTML2 §10.3.1](https://www.w3.org/TR/ttml2/#style-value-alpha) defines the numeric alpha interpretation: zero is transparent, one opaque, values outside the interval are clamped, and NaN is interpreted as zero. Authors should use finite values in the interval. Actual rendering can quantize an alpha to the nearest supported level, resolving a tie upward. Check the chosen profile too; [IMSC 1.2](https://www.w3.org/TR/ttml-imsc1.2/) does not support all TTML2 features.

## Synthetic inspection example

Consider three **nonoverlapping**, otherwise opaque glyph marks within an active region of opacity 0.5. All three spans have the same active interval [2, 5) seconds, no other paint effects and no animation.

| Source text | Span opacity | Simplified effective alpha |
|---|---:|---:|
| Check | not specified (1) | 0.5 |
| valve | 0.4 | 0.2 |
| now | 0 | 0 |

In this isolated-mark example, the region factor multiplies the span factor once. The source's full text is still `Check valve now`. A text-record export may preserve all three words and the timing with a note about lost styling. A visual-fidelity export must preserve the transparency behavior, which ordinary SRT cannot represent. Do not infer that the speaker actually said those words just because the source contains them.

For the illustrative animation case, a single fully opaque mark in a region fading linearly from 0 to 1 over [2, 5] has mathematical alpha 0 at 2s, 0.5 at 3.5s and 1 at 5s, before quantization; if the caption's active interval ends at 5s, that final value is a boundary of the interpolation, not evidence the cue is still visible then. Text extraction should not manufacture a new word or segment at each opacity step. These are simplified calculations, not a general compositing algorithm for overlapping text, backgrounds, or nested groups.

## Verification checklist

1. Keep the original TTML, referenced styles, profile, timing and any animation.
2. Resolve the effective region and content styles; a missing explicit opacity is not automatically zero.
3. Compare textual content independently from its visible presentation. Record the chosen export policy, especially fully transparent spans.
4. If a visual replica is required, use a compatible rendering/export format and compare actual frames at fixed timestamps. Do not promise equivalent SRT appearance.
5. If only a transcript is needed, compare source words and timestamps without guessing text from missing pixels. Obtain authorization before collecting media or repairing a source.

[TubeText YouTube Transcript & Subtitles API](https://apify.com/tubetext/youtube-transcript-fast) provides transcript and optional timestamp/subtitle outputs for supported authorized sources. The example above is a separate educational fixture: it does not demonstrate TTML ingestion, rich-style retention, visual rendering or recovery of missing audio by the Actor. No live Actor or player was run.
