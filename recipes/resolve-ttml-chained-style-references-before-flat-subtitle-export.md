# Resolve TTML chained style references before flat subtitle export

When one subtitle appears in the wrong color or typeface, its text and timing may still be intact. A TTML style identifier can refer to other style definitions; reading only the first reference or the outer paragraph can create a misleading diagnosis.

## Resolve declarations in their specified order

The W3C [TTML2 Recommendation, sections 10.4.1 and 10.4.4](https://www.w3.org/TR/ttml2/#semantics-style-resolution-processing-sss) defines style resolution. In the simple case below, follow referenced style definitions recursively, merge references in the order listed, and then apply directly specified properties. A later value of the same property replaces the earlier value, while properties not overridden remain in the set. Cyclic references are errors. General TTML also has inheritance, conditions, nested styles, animation and region processing; the fixture does not implement those.

## Original minimal instructional example

```xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:tts="http://www.w3.org/ns/ttml#styling"
    xml:lang="en">
  <head><styling>
    <style xml:id="base" tts:color="white" tts:fontStyle="italic"/>
    <style xml:id="signal" style="base" tts:color="cyan"/>
    <style xml:id="alert" tts:color="yellow" tts:fontWeight="bold"/>
  </styling></head>
  <body><div>
    <p begin="1s" end="3s" style="signal alert">Ready now.</p>
    <p begin="4s" end="6s" style="alert signal">Wait there.</p>
    <p begin="7s" end="9s" style="signal alert" tts:color="lime">Go ahead.</p>
  </div></body>
</tt>
```

| Cue | Time | Declared references | Resolved explicit color | Other explicit properties |
|---|---|---|---|---|
| 1 | 1–3 s | signal alert | yellow | italic, bold |
| 2 | 4–6 s | alert signal | cyan | italic, bold |
| 3 | 7–9 s | signal alert plus inline color | lime | italic, bold |

The second cue's order matters: the signal style brings the base style's italic property and its own cyan color, but it does not specify font weight, so the alert's bold declaration stays. The third cue's directly specified color prevails after merging the referenced styles. Reordering the style reference list indiscriminately changes the expected styling. None of the three style changes adds or removes words.

A plain-text/timed SRT handoff deliberately omitting visual styles would still preserve these three cues:

```srt
1
00:00:01,000 --> 00:00:03,000
Ready now.

2
00:00:04,000 --> 00:00:06,000
Wait there.

3
00:00:07,000 --> 00:00:09,000
Go ahead.
```

This is a structure/timing illustration, not a faithful visual conversion. Some SRT players support limited styling; support varies. Where color or weight conveys meaningful speaker distinction or emphasis, keep the original TTML, clarify the requested accessible target representation with the content owner, and review the actual rendered captions. Do not invent speaker names from colors.

## QA before purchasing another transcription

- Keep the authorized source file and record its profile, cue intervals, text and style IDs. Validate style references against declarations in the styling section; report missing references or loops rather than assuming defaults or silently stripping them.
- Compare explicit resolved properties separately from textual and temporal differences. Inheritance, relative lengths, region layout, fonts and renderer differences can affect the final display.
- Check the target player at the relevant times, record whether the change is purely visual, and preserve any meaningful cues. If all words and time intervals are already present, generating a second transcript does not repair a reference-resolution or rendering issue.
- [TubeText Any Video Transcription](https://apify.com/tubetext) provides documented transcript/timestamp options for supported inputs across its Actors. Use the specific Actor's current schema and pricing if authorized audio is actually missing text. Do not rely on a transcript API to implement TTML style resolution, verify the target render or recreate meaningful visual distinctions.

Static XML inspection and 16 checks on this invented fragment were performed, including both reference orders, inline override, unchanged text/times, an intentionally invalid cyclic reference and a missing reference. No full TTML processor, player, subtitle publication, transcription or Actor run was tested.
