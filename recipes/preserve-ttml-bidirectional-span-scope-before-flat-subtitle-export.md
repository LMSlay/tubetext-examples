# Preserve TTML bidirectional span scope before flat subtitle export

Arabic or Hebrew dialogue can include English product names, numbers and punctuation. A subtitle may have the correct words and timestamps but display their order incorrectly if conversion loses the source direction controls. This is a structural-format problem, not automatically a speech-recognition error.

## Conversion checklist

1. Save the original TTML, its declared profile and the approved video/audio pairing.
2. Resolve referenced styles and region assignment before reading individual cue text.
3. Record the effective paragraph direction separately from inline span direction.
4. For a region, check explicit direction first, then the direction derived from the specified writing mode, then the default. Do not assume every language label sets the direction.
5. Remember that direction can inherit; the Unicode bidi mode does not inherit as a style property.
6. Distinguish the plain mode, embedding, directional override and isolate. An isolate prevents its internal direction from altering surrounding text; a forced override is not the same as an embedding.
7. Preserve the original logical codepoint order of spoken text, including numbers and punctuation. Do not reverse the stored text to imitate a screenshot.
8. Track start and end of each inline directional scope; a child resetting its own bidi style is not a reason to drop the enclosing span.
9. Record source direction settings and source span offsets in a separate audit record if the target representation lacks them.
10. When testing a plain-text representation, check control-character pairing and preserve the original source for recovery; never add invisible controls blindly.
11. Keep cue start/end unchanged unless there is independent timing evidence.
12. Inspect both logical text and visible playback with a trusted reader who knows the language. Preserve combining marks, joined letters and punctuation.
13. Test the actual playback platform, width and font; saving a file successfully does not establish visual fidelity.
14. If the flattened format cannot preserve the presentation, deliver the original/richer file or explicitly report the layout loss. Do not silently substitute new transcription.

## Synthetic structural fixtures

The examples below are invented fragments, not a complete TTML document. The `tts` prefix represents TTML styling. For tests, compare both the resolved style/scope audit and actual visible output; the latter is still a required separate acceptance step.

| Input pattern | Expected audit |
|---|---|
| A paragraph targeting a region with specified `tts:writingMode="rltb"` and no explicit direction | Region-derived right-to-left default, unless another applicable style changes the paragraph |
| Same region with explicit `tts:direction="ltr"` | Explicit region direction wins over the writing-mode-derived value |
| `<p tts:direction="ltr">Order <span tts:direction="rtl" tts:unicodeBidi="isolate">שלום 21</span> next</p>` | LTR outer paragraph; right-to-left isolation scoped to the Hebrew phrase |
| Same fragment but `tts:unicodeBidi="embed"` | RTL embedding, not isolated from surrounding direction resolution |
| `<span tts:direction="rtl" tts:unicodeBidi="bidiOverride">ABC</span>` | Store ABC in logical order; the isolated simple run is visually ordered CBA by the override when rendered |
| Child span inside an override without a bidi style of its own | Its own computed mode defaults to normal; enclosing directional scope remains relevant |
| Logical content unchanged but visual punctuation or order changes on conversion | Direction/layout mismatch candidate; do not report incorrect words without evidence |

A useful audit-only notation for an isolated RTL span is `RLI [logical text] PDI`; these are names, not literal marks to insert into a subtitle. Unicode RLI is U+2067 and PDI is U+2069. A span with forced RTL override instead has different semantics (RLO U+202E, terminated by PDF U+202C). Do not routinely map every RTL span to an override. If a particular target uses actual Unicode controls, validate a safe conversion against the source and the target renderer; the audit notation alone is not a converter.

## Where transcript tools fit

TubeText's caption and transcription tools can help obtain text or timed subtitles from supported, authorized sources. Use their output as a reference for words and timing where available. This guide does not assert that any Actor parses bidirectional TTML, preserves its styling, or converts and renders these fixtures. No Actor or target-player test was run for this static article. See [the existing tools](https://apify.com/tubetext) and their current input/output documentation.

## References

- [TTML2, direction and its special resolution rules](https://www.w3.org/TR/2018/REC-ttml2-20181108/#style-attribute-direction)
- [TTML2, unicodeBidi](https://www.w3.org/TR/2018/REC-ttml2-20181108/#style-attribute-unicodeBidi)
- [Unicode Bidirectional Algorithm, directional formatting controls](https://www.unicode.org/reports/tr9/#Directional_Formatting_Characters)

Checked 2027-01-01.
