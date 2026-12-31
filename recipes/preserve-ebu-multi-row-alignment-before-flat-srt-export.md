# Preserve EBU multi-row alignment when exporting flat SRT

Two subtitles can have the same words, line breaks and times but different alignment. This is not a reason to transcribe the audio again.

In [EBU Tech 3380, Annex C](https://tech.ebu.ch/files/live/sites/tech/files/shared/tech/tech3380v1_0_1.pdf#page=44), the longest rendered row follows `tts:textAlign`. Shorter rows may be positioned relative to that longest row using `ebutts:multiRowAlign`. The automatic setting leaves ordinary text alignment unchanged; a single row is unaffected by multi-row alignment. [IMSC 1.1 section 8.4.13](https://www.w3.org/TR/ttml-imsc1.1/) describes inheritance and application to paragraphs, and notes that EBU-TT-D specifies this attribute on style elements. Use the actual input profile and renderer.

## Synthetic layout check

A short TTML excerpt, not a full profile-conformance fixture:

```xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:tts="http://www.w3.org/ns/ttml#styling"
    xmlns:ebutts="urn:ebu:tt:style" xml:lang="en">
  <head>
    <styling>
      <style xml:id="centerStart" tts:textAlign="center" ebutts:multiRowAlign="start"/>
      <style xml:id="centerEnd" tts:textAlign="center" ebutts:multiRowAlign="end"/>
      <style xml:id="centerAuto" tts:textAlign="center" ebutts:multiRowAlign="auto"/>
    </styling>
  </head>
  <body><div>
    <p style="centerStart" begin="1s" end="3s">Check result<br/>Ready.</p>
    <p style="centerEnd" begin="3s" end="5s">Check result<br/>Ready.</p>
    <p style="centerAuto" begin="5s" end="7s">Check result<br/>Ready.</p>
    <p style="centerStart" begin="7s" end="9s">Check result</p>
  </div></body>
</tt>
```

For illustration only, take a left-to-right horizontal region with width 24 layout units, a 12-unit longest row and a 6-unit shorter row. Those are assumed rendered widths, not a general character-count-to-width conversion.

| Computed ordinary alignment | Multi-row alignment | Long row left / right | Short row left / right |
|---|---|---|---|
| center | start | 6 / 18 | 6 / 12 |
| center | end | 6 / 18 | 12 / 18 |
| center | auto (ordinary center) | 6 / 18 | 9 / 15 |
| center | start; single row | 6 / 18 | not present |

Real layout also involves actual fonts, line padding, wrapping, writing direction and region geometry. Do not read these synthetic coordinates as expected pixel positions.

Each of the first three paragraphs can become the same two lines of plain SRT text at its respective interval. The differing placement intent is not portable in a plain SRT. Preserve the original TTML, profile, effective alignment information and intended delivery renderer; use a separate text-only copy if permitted. Do not inject spaces to approximate positions across fonts, change cue times, or turn line alignment into a duplicate-text signal.

## Acceptance

- Check every paragraph's time range and ordered text, including explicit line breaks.
- Resolve styles and inheritance in the source rather than substituting default alignment for an unknown style.
- Keep a presentation-loss flag separate from text and timing validation.
- Compare the source and delivered file in the actual target player if placement matters. This guide only validates XML/text and simplified geometry offline; it is not a visual rendering test.

For already available caption text, [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast) documents caption extraction, timecodes and optional SRT output. It is not a TTML/EBU styling or alignment renderer. Do not promise a lossless TTML conversion or re-run paid speech recognition to repair visual positioning. Related: [preserve source line breaks](check-ttml-xml-space-and-forced-line-breaks-before-srt-export.md) and [check cell resolution](check-ttml-cell-resolution-before-subtitle-layout-conversion.md).
