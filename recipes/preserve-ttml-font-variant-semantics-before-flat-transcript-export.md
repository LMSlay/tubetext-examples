# Preserve TTML font-variant meaning before exporting a flat transcript

Text in a TTML cue may use typographic variants to convey important meaning. A flattened scientific lesson caption can have every character present and still lose the distinction between a baseline numeral and an exponent.

The [TTML2 fontVariant rule](https://www.w3.org/TR/ttml2/#style-attribute-fontVariant) describes the inherited glyph-variant property, including superscript and subscript. Its default is normal; a conforming presentation processor uses normal when the calculated variant is unsupported. This property selects glyph presentation, not a new character string. Do not replace every styled letter with a different Unicode character or assume that every superscript is a mathematical exponent.

## A fictional two-cue source

```xml
<tt xmlns="http://www.w3.org/ns/ttml" xmlns:tts="http://www.w3.org/ns/ttml#styling"><body><div><p begin="1s" end="3s">H<span tts:fontVariant="sub">2</span>O; x<span tts:fontVariant="super">2</span>.</p><p begin="4s" end="6s"><span tts:fontVariant="super">A<span>B</span><span tts:fontVariant="normal">C</span>D</span>; area m².</p></div></body></tt>
```

The first cue displays the 2 in H2O as a subscript and the 2 after x as a superscript. The source nevertheless contains the ordinary character U+0032 in both positions. The second cue has an inherited superscript run, a nested return to the baseline, a continued superscript run, and a literal U+00B2 at its end.

| Cue and text run | Effective font variant | Source characters |
|---|---|---|
| 1: H | normal | H |
| 1: 2 | sub | 2 |
| 1: O; x | normal | O; x |
| 1: 2 | super | 2 |
| 1: . | normal | . |
| 2: A | super | A |
| 2: B | super (inherited) | B |
| 2: C | normal (override) | C |
| 2: D | super (returns to enclosing run) | D |
| 2: ; area m². | normal | ; area m². |

A simple plain-character extraction would produce this SRT (without the visual semantics):

```srt
1
00:00:01,000 --> 00:00:03,000
H2O; x2.

2
00:00:04,000 --> 00:00:06,000
ABCD; area m².
```

This is not a faithful scientific subtitle. A reviewed reading-copy derivative might use "H2O; x^2." if the author confirms the exponent meaning; preserve the exact original and style metadata as the authoritative source. The literal squared character in the second cue must not be silently normalized away just because the first cue uses font styling.

## Handoff checklist

- Resolve style references and inheritance for each text run before stripping markup. Store source cue ID or ordinal, begin/end and the text run's style as separate fields.
- Keep explicit source characters (including literal superscripts), and preserve the inherited or reset variant. If producing a derivative designed for math or science readers, have a qualified editor verify any semantic rewrite, both visually and in the intended accessible reading representation.
- Do not change a cue's timing, delete a styled numeral, or invent a spoken word solely due to glyph styling. If the target editor cannot preserve the source typography, supply the original rich caption alongside the plain export and disclose the loss.
- Test the destination player, font coverage and accessibility output separately. Preserved code points and intervals alone do not verify the rendered appearance or spoken interpretation.

TubeText's [Any Video & Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript) documents timed text and optional subtitle output for supported media. It is not a TTML2 renderer or a mathematical notation validator. This fixture checks text-run inheritance and times offline; no live source, Actor, renderer, font or destination upload was used.
