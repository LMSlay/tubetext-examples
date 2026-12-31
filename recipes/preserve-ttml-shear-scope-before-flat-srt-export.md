# Preserve TTML shear scope before a flat SRT export

Japanese subtitles can deliberately use slanted vertical lettering. If a conversion retains the text but changes the appearance, don't automatically replace the typography with italic tags or rerun speech recognition.

## Identify what is being transformed

The [TTML2 Recommendation](https://www.w3.org/TR/ttml2/) describes separate styling operations:

| Property | Presentation scope | Initial value |
|---|---|---|
| `tts:fontShear` (§10.2.20) | Glyph areas for spans | 0% |
| `tts:lineShear` (§10.2.28) | Each line area produced by a paragraph | 0% |
| `tts:shear` (§10.2.39) | Outermost block area of a paragraph | 0% |

These properties are inheritable, but their application scopes differ. Resolve style references and content inheritance before deciding what is actually transformed. The direction follows the inline axis, so the same intended shear can act differently in vertical and horizontal writing.

[IMSC 1.2 §9.5.16](https://www.w3.org/TR/ttml-imsc1.2/) specifically advises using paragraph shear for Japanese slanted text. It explains why simply requesting an italic or oblique font face need not reproduce the intended visual treatment. Check the target profile's permitted features before choosing an alternative TTML property.

## Small synthetic fixture

These are fragments for a full TTML2 document, not complete standalone captions. Assume the `tts` namespace is defined and the region is set up with vertical writing mode. The spoken content and timings are intentionally identical.

```xml
<p begin="2s" end="5s" tts:shear="20%"><span>受付は九時です。</span></p>
<p begin="2s" end="5s" tts:lineShear="20%"><span>受付は九時です。</span></p>
<p begin="2s" end="5s"><span tts:fontShear="20%">受付は九時です。</span></p>
```

Treat these as three separate variants, not three simultaneously displayed cues. A converter must not collapse all three operations into one style just because their numeric values match.

TTML2 §10.4.5.3 describes the transformation relative to the inline direction. In a simplified geometric example, suppose the *resolved* shear coefficient is 0.5 (the tangent of the used angle, not a raw TTML percentage). A point (20, 10) transforms to (25, 10) when the inline axis is X and to (20, 20) when the inline axis is Y, around the origin of this illustration. Negative coefficient reverses the displacement. Zero leaves the point unchanged. This illustrates direction only; it is not a mapping of the fixture's 20% value, a glyph positioning algorithm or a real caption rendering.

Block and line shear can also change the available inline fitting space, so line breaks need review. The original style, font, writing mode, actual area dimensions and renderer govern the result.

All three snippets can yield the same plain caption:

```srt
1
00:00:02,000 --> 00:00:05,000
受付は九時です。
```

Identical text and cue boundaries are useful transcription checks. They cannot show which portion was transformed or certify the vertical layout.

## Export checklist

1. Identify source profile, writing mode, affected elements and resolved shear values. Retain the original styled asset.
2. Keep inherited style, explicit zero overrides, line breaks, language tags, and actual timing as separate evidence.
3. Compare source and destination with the intended renderer, font and viewport. If the target is only plain SRT, explicitly flag loss of vertical layout and shear; don't invent inline italic tags to claim equivalence.
4. If the target must reproduce appearance, use a supported styled format or an independently approved rendering. Check clipping and wrapping with actual media.
5. If text and timing are already valid, avoid paying for a second transcription just to address the layout mismatch.

[TubeText Audio Transcription](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) documents timestamped text and SRT/VTT output for supported audio/video. It is not a verified TTML2 or IMSC style converter. This is a static synthetic example, not a player render, conformance test or an Actor run.
