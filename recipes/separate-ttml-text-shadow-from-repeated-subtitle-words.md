# Separate TTML text shadows from repeated subtitle words

If subtitle lettering looks doubled in a frame, check the original timed text before asking a transcription model to remove repeated words. TTML2 can render more than one shadow behind a single glyph. Those shapes are a presentation effect, not additional text in the caption.

## Original synthetic TTML2 fixture

```xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:tts="http://www.w3.org/ns/ttml#styling"
    xml:lang="en">
  <body>
    <div>
      <p begin="1s" end="3s"><span tts:textShadow="2px 1px 0px black, -1px -1px 0px blue">Turn <span tts:textShadow="none">left</span> here.</span></p>
      <p begin="4s" end="6s">Wait, wait.</p>
    </div>
  </body>
</tt>
```

The first cue has one text sequence, with two shadow decorations specified on the outer span. The nested span overrides the inherited shadow style for “left”. In a conforming presentation supporting the feature, the decoration order and offsets affect the drawn glyphs, not the string.

The second cue intentionally repeats a word. A text export must keep this literal repetition, unlike the extra visual shadow shapes. For a simplified reading copy, the expected two payloads are:

| Time range | Text |
|---|---|
| 1–3 s | Turn left here. |
| 4–6 s | Wait, wait. |

A plain SubRip export of these two cues can retain the basic text and intervals without providing the original TTML shadow effects.

## Check before re-transcribing

1. Preserve the original TTML plus the source media identifier. Inspect text nodes separately from styling attributes and computed style inheritance.
2. A shadow value contains horizontal and vertical offsets, optionally blur and color. Positive and negative offsets move the drawn effect in different directions. Multiple entries are a comma-separated list; never append values to the transcript as spoken content.
3. Verify nested style overrides separately from text extraction, and preserve the actual repeated words, punctuation, cue timing and any real overlapping cues.
4. If the exported text is correct but lettering looks different, test the TTML profile and renderer's supported styling instead of rerunning ASR. An unsupported computed shadow may be rendered with no shadow; SRT is not a portable TTML presentation representation.
5. If the issue is in the original audio rather than the display, listen to the authorized media. Text alone cannot establish which repeated words were actually spoken.

[TubeText Any Video & Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) documents optional SRT, WebVTT and timestamped segments for supported authorized audio or video. It does not promise TTML style preservation or round-trip rendering. Reuse an existing timed-text file where possible.

Reference: [W3C TTML2](https://www.w3.org/TR/ttml2/), sections 10.2.47, 10.3.35 and 10.3.40. Static XML and text/time accounting only; no renderer, media playback, ASR or paid Actor run.
