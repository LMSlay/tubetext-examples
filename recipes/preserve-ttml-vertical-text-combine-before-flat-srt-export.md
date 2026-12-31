# Keep Japanese vertical subtitle text-combine information before exporting SRT

A Japanese subtitle can contain horizontally grouped digits inside a vertical column (縦中横, tate-chū-yoko). A flat SRT may contain every character and have perfectly correct timestamps while losing that layout. Do not buy a second transcription solely because a vertically set number looks different in a plain-text export.

## Check the source's presentation intent

[TTML2 §10.2.42](https://www.w3.org/TR/ttml2/#style-attribute-textCombine) defines `tts:textCombine` on spans. In vertical writing, `all` requests horizontal combination of the affected text; `none` requests no combination. In horizontal writing, the property has no presentation effect. It is inherited, and combination cannot extend across element, bidirectional, or non-glyph-area boundaries. Glyph selection, sizing and actual rendering remain processor-dependent.

[IMSC 1.2 §7 feature constraints](https://www.w3.org/TR/ttml-imsc1.2/) permits text combine in its Text Profile, not its Image Profile. Check which profile and processor the source uses rather than assuming every TTML implementation supports it.

## Original synthetic source, intentionally small

This fragment uses explicit styles; it is a TTML illustration, not a full IMSC conformance test.

```xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:tts="http://www.w3.org/ns/ttml#styling" xml:lang="ja">
  <head><layout>
    <region xml:id="v" tts:writingMode="tbrl"/>
    <region xml:id="h" tts:writingMode="lrtb"/>
  </layout></head>
  <body><div>
    <p region="v" begin="1s" end="3s">第<span tts:textCombine="all">12</span>回</p>
    <p region="h" begin="3s" end="5s">第<span tts:textCombine="all">12</span>回</p>
    <p region="v" begin="5s" end="7s">第<span tts:textCombine="none">12</span>回</p>
    <p region="v" begin="7s" end="9s">第<span tts:textCombine="all">1</span><span tts:textCombine="all">2</span>回</p>
  </div></body>
</tt>
```

| Interval | Original presentation intent | Flat text |
|---|---|---|
| 1–3 s | Vertical, grouped 12 | 第12回 |
| 3–5 s | Horizontal, combine irrelevant | 第12回 |
| 5–7 s | Vertical, no explicit grouping | 第12回 |
| 7–9 s | Vertical, two separate element boundaries | 第12回 |

All four cues have equal text. Do not deduplicate or coalesce the cues based on their literal text, or join the spans and infer one combined number. A simple SRT exports four intervals and four identical strings; it does not encode the TTML writing-mode and text-combination instruction in a portable way.

## Preserve two deliverables when layout matters

1. Keep the original authorized timed-text asset (including style definitions, region references and language).
2. Export a separate reading/search copy. Maintain start/end and Unicode character order; do not substitute full-width digits or insert arbitrary spaces to imitate the rendered combination.
3. Flag vertical layout, grouping boundaries and applicable profile as presentation review requirements. Resolve referenced and inherited styles with a conforming processor; scanning only direct attributes misses styled spans. A screenshot or renderer check at the target display size is needed for visual acceptance.
4. Compare actual playback at the four boundaries and test with the target player/font. Correct words and cue timing alone do not prove layout equivalence.

## Where TubeText fits

The [YouTube Transcript Actor input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) exposes language preferences, optional `includeSrt` and optional `includeSegments` (text, start, duration). For an authorized video, compare its reading copy to the original text and cue boundaries. Set `aiFallback:false` when the task is specifically to inspect existing captions rather than order a missing-caption transcription; this is not a statement that the Actor run has no charges. The schema does not establish TTML styling retention, TTML conversion, vertical rendering, or source asset retrieval. Keep the original separately if available. For publication or a visual master, use a timed-text renderer and review the actual display.

The example is static original text, not an Actor run, a renderer test, or a demonstration of identical TTML and SRT presentation.
