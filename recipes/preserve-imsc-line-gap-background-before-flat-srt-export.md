# Preserve IMSC line-gap background evidence before exporting flat SRT

Two timed-text documents may have identical cue strings and times but different caption backgrounds. A subtitle viewer that exports text-only SRT may lose the contrast area between lines, even though transcription and timing are correct.

The [W3C IMSC Text Profile 1.3 Recommendation](https://www.w3.org/TR/ttml-imsc/) defines `itts:fillLineGap` in section 8.4.4. On a paragraph, `true` extends the background of its descendant inline span areas to the before and after boundaries of their respective line areas (vertically in the horizontal-writing example below). The initial value is false, the property is inherited and it is subject to the style-resolution rules in section 8.15. It is a background geometry property, not a line-break or timing property.

## A fictional style fragment

This is an illustrative fragment, not a standalone conforming delivery document. The IMSC styling prefix is bound to `http://www.w3.org/ns/ttml/profile/imsc1#styling`.

```xml
<style xml:id="boxed" tts:lineHeight="150%" itts:fillLineGap="true"/>
<style xml:id="plain" tts:lineHeight="150%" itts:fillLineGap="false"/>
<style xml:id="ink" tts:color="#ffffff" tts:backgroundColor="#000000"/>

<p begin="00:00:04.000" end="00:00:07.000" style="boxed">
  <span style="ink">Mind the step.</span><br/>
  <span style="ink">The door is open.</span>
</p>
```

As a simplified layout example, assume two contiguous 24-pixel line areas in horizontal writing, and span backgrounds that would otherwise cover only y = 4–20 and 28–44 pixels, with overlapping horizontal extent. With the property false, these leave a vertical gap of 8 pixels in the overlapping extent. With the property true, the backgrounds cover y = 0–24 and 24–48 respectively, so that gap is removed. Actual font metrics, line areas and region bounds depend on the presentation processor; these numbers are not a renderer measurement.

The effect does not set a background color on a transparent span, fill the entire region horizontally, add a line of text, or extend the cue's visible time. If a second line is narrower, the property is not evidence of an opaque full-width rectangle.

Both the boxed and plain versions can yield the same basic text rendition:

```srt
1
00:00:04,000 --> 00:00:07,000
Mind the step.
The door is open.
```

That is a valid reading-copy example but cannot distinguish the original background treatments.

## Verification checklist

- Keep the original timed-text file with resolved styles, namespaces, original line breaks, background colors, region and cue timing. Resolve the effective value from the style references and inheritance, not just from the literal paragraph attributes.
- Preserve a separate record of any active style changes. Since the extension supports discrete animation, a single flag for the whole document cannot prove every paragraph was rendered the same way.
- Inspect the original and delivery renderer on the actual video, especially bright areas behind captions. Compare whether contrast is preserved in the intervening line gap. Do not infer an accessibility conformance result from the exported text alone.
- If the target explicitly requires flattened SRT or TXT, label layout fidelity as unverified and keep the styled source available. Do not change cue duration or insert blank lines as an attempted substitute for the background effect.
- Use an appropriate styled subtitle format or separately validated rendered version when visual fidelity is a delivery requirement. Do not claim a basic SRT export automatically preserves IMSC styling.

For workflows using [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast), plain-text and timed subtitle outputs serve as transcript evidence, not as an IMSC presentation renderer or a restoration of style metadata. If layout matters, retain the separately authorized original timed-text file. See [multi-row alignment](preserve-ebu-multi-row-alignment-before-flat-srt-export.md) for an independent horizontal-layout issue.

All text and geometry are synthetic. No subtitle player, Actor, AI or media download was run.
