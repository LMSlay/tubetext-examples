# Resolve TTML font size and line height before flat subtitle export

**Use case:** A caption file looks fine in one player but the spacing changes in a different player or after export to SRT. Check the source typography separately from transcript accuracy. This is a static QA example, not a live renderer or a TubeText conversion test.

## Why the distinction matters

TTML distinguishes authored, computed and presentation-time values. In ordinary inheritance a relative size is resolved at its reference element before being passed to descendants. For font size, a percentage uses the nearest styled ancestor's resolved font size (a region uses cell dimensions instead). A line-height percentage uses the element's own font size; an inherited resolved length is not a new percentage expression. In contrast, the keyword `normal` remains a keyword during inheritance and is resolved during layout. See [TTML2 fontSize](https://www.w3.org/TR/ttml2/#style-attribute-fontSize), [lineHeight](https://www.w3.org/TR/ttml2/#style-attribute-lineHeight) and [computed values](https://www.w3.org/TR/ttml2/#style-value-computed).

## Worked example: arithmetic, not a rendered subtitle

Assume ordinary TTML2 horizontal writing, a square 40 px inherited font size, an explicitly styled parent paragraph with `fontSize=80%` and `lineHeight=125%`. No ruby, animations, font substitution or renderer scaling.

| Check | Calculation | Expected computed value |
|---|---|---|
| Paragraph font | 40 × 0.80 | 32 px |
| Paragraph line height | 32 × 1.25 | 40 px |
| Nested span with fontSize 150% | 32 × 1.50 | 48 px |
| Its unstyled nested span | inherit 48 | 48 px |
| Wrongly reapply 150% | 48 × 1.50 | 72 px (incorrect) |
| First nested span inherits line height | inherit 40 | 40 px, not 60 px |
| Equivalent length deliberately specified on paragraph | 40 px | 40 px |
| Separate 32 px paragraph with normal and unavailable metrics | 1.25 × 32 | 40 px only as recommended fallback, not universal |

Do not infer actual glyph bounding boxes or clipping from these numbers: baselines, font metrics, line stacking and region bounds still matter. If the line-height is explicitly changed at an appropriate element, calculate it in that local context; keep inline half-leading distinct from the actual paragraph layout.

## Review checklist

1. Keep the original TTML and its exact timing expressions, source version and profile.
2. Resolve style references and their precedence before reading individual inline attributes.
3. Record which element owns each relative expression.
4. Record the width and height components of font size separately if specified independently; do not silently average them.
5. Do not resolve a region percentage against a text ancestor.
6. Keep resolved ancestor values separate from the authored relative expressions; do not multiply inherited values twice.
7. Audit paragraph line height independently of glyph size, including inherited length and `normal`.
8. If metrics are available, `normal` depends on the selected font metrics; do not make 125% a fixed specification for all players.
9. Inspect ruby separately; the general font-size inheritance example does not cover its special rules.
10. Check writing mode: the line-stack direction changes for vertical text.
11. Identify the exact target profile. [IMSC Text Profile 1.3, §8.1.16](https://www.w3.org/TR/ttml-imsc/) recommends explicit non-normal line height for paragraphs; its cell-unit restrictions also differ from general TTML2.
12. Compare actual rendering at the authoring and delivery resolutions with the intended font and substitute-font fallback.
13. For flat SRT delivery, explicitly declare which visual attributes are lost; keep original TTML or a rich-format sidecar when they matter.
14. Review cue text, start/end, line breaks and accessibility separately from appearance; passing transcript QA does not prove rich layout fidelity.

## Where TubeText fits

[TubeText Any Video & Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript) and [YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast) are candidates when you need text/timestamps or supported subtitle outputs from authorized media. Review the selected Actor's current schema and billing terms before requesting processing. They are not presented here as TTML layout-preserving processors, certified captioning services, or renderers. If visual styling must survive, preserve the original TTML and validate with the intended player. No media extraction, AI processing, or paid Actor run was performed for this example.
