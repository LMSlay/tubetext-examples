# Verify CJK caption layout after web export

The delivery player is the acceptance surface. An editor preview can show the right words while the delivered player wraps, spaces, or clips those same words differently. Diagnose the rendered layout before editing the transcript or paying to transcribe it again.

## A real report, not a reproduced defect

[Remotion issue #14107](https://github.com/remotion-dev/remotion/issues/14107) describes justified Chinese and Japanese captions bunching up, wrapped Korean captions shifting, and mixed Latin–Chinese captions differing between preview and web export. Those are the reporter's observations, not measurements from this guide or proof of a universal renderer bug. [CSS Text Level 3](https://www.w3.org/TR/css-text-3/) describes wrapping and justification, including language-sensitive behavior. It does not guarantee identical output across fonts or renderers.

## Compare the same cue, twice

1. Pick a failing cue and a nearby passing cue. Record the cue ID, start/end time, exact text including punctuation, and a timestamp well inside each cue. Identify the same export revision in both views.
2. Record viewport or composition dimensions, intended caption width and margins, font and loaded fallback, font weight, caption language, alignment, and wrapping settings. For web playback include the browser and scale. For burned-in captions also record the export dimensions; changing browser CSS cannot repair pixels already in the video.
3. Compare preview with the exact file or page the viewer receives. Check the center and edges of each line, punctuation at a break, clipped glyphs, unexpected spacing, and overlap with neighboring lines. Compare text separately against the approved cue; a visual wrap isn't itself a content edit.
4. Change one layout input at a time in a copy. If a font has not loaded, correct that first. If justified lines bunch up, compare the same cue with start alignment. If a cue wraps, verify that width, line height, and gap leave enough space in the delivery crop. Review across narrow and wide supported sizes.
5. Approve the exact delivered revision only if the text and timing are unchanged and the captions are readable. If the variants are intentionally different, document which difference is acceptable. Do not inject ASCII spaces into CJK text or rerun ASR to hide a renderer issue.

## Synthetic acceptance checks

These are fixtures, not browser runs or evidence that an exporter has been fixed. Use approved sample text, not production subtitles with personal information.

| Fixture | Expected decision |
| --- | --- |
| Chinese cue fits at both target widths, all glyphs visible | Pass |
| Chinese justified line bunches up on export only | Hold layout; compare start alignment at the same width |
| Japanese punctuation appears alone at the start of a visually misleading line | Hold for language-aware break review |
| Japanese fallback changes shape but text remains readable and style explicitly allows it | Pass the documented variant |
| Korean cue wraps only at the supported narrow viewport, with no cut or overlap | Pass if both lines stay inside the caption area |
| Korean second line clips at the bottom | Hold and review line height and crop |
| Mixed Latin–Chinese cue loses a character on export | Hold; compare export text before touching layout |
| Mixed cue reflows with no text loss, clipping, or confusing break | Pass after readability check |
| Preview and export use different cue timestamps | Compare the same cue and interior timestamp before diagnosing |
| Export screenshot was taken before the font loaded | Retest when the intended font is loaded |
| Two adjacent lines overlap in the exact delivery player | Hold the delivery revision |
| Burned-in file has a cropped glyph at native export size | Fix the render and re-export; player styling is not the repair |

Keep the cue identifier, export revision, target dimensions, screenshot pair, and the one setting that changed. A layout-only failure isn't evidence that the transcript or its timestamps need replacing.
