# Preserve TTML emphasis marks separately from transcript characters

A Japanese subtitle can show dots next to glyphs without containing any dots in its dialogue. Conversely, a typed interpunct may be part of a product name or a person's name. When preparing a plain-text transcript or basic SRT, distinguish those cases before paying for another transcription.

## A small original fixture

This is a synthetic TTML2 fragment, not captured subtitles or a live converter result. Assume a normally visible horizontal region, no additional styles, and no timing overrides.

```xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:tts="http://www.w3.org/ns/ttml#styling" xml:lang="ja">
  <body><div>
    <p begin="00:00:02.000" end="00:00:05.000">次は<span tts:textEmphasis="filled dot before">重要</span>な点。</p>
    <p begin="00:00:06.000" end="00:00:08.000"><span tts:textEmphasis="open circle after">確認</span>・記録</p>
    <p begin="00:00:09.000" end="00:00:11.000"><span tts:textEmphasis="filled sesame before">再<span tts:textEmphasis="none">確</span>認</span></p>
  </div></body>
</tt>
```

| Cue | Begin / end | Plain text | Style metadata to retain separately |
|---|---|---|---|
| 1 | 2 / 5 s | 次は重要な点。 | 重要: filled dot, before |
| 2 | 6 / 8 s | 確認・記録 | 確認: open circle, after; ・ is literal |
| 3 | 9 / 11 s | 再確認 | 再 and 認: filled sesame, before; 確: none |

A text-only export might be:

```srt
1
00:00:02,000 --> 00:00:05,000
次は重要な点。

2
00:00:06,000 --> 00:00:08,000
確認・記録

3
00:00:09,000 --> 00:00:11,000
再確認
```

The plain text is not a styled replacement for the TTML source. Keep the original file or explicit emphasis spans if editorial emphasis must survive.

## Acceptance checks

- Compare the dialogue text with the source's text nodes, not characters copied from a rendered screenshot.
- Compare each cue's start/end and cue count before changing the audio pipeline.
- Resolve inherited style and nested overrides separately. Cue 3 retains the middle character even though its emphasis is disabled.
- Never delete all punctuation just because a caption renderer draws emphasis dots; cue 2 has a real interpunct.
- If the text and timestamps are intact but the emphasis is absent, mark it as a presentation conversion limitation rather than a missing-transcript failure.
- Use an actual TTML-capable renderer and inspect the target device if styles are required. This example does not certify a player, font, writing mode, or profile.

For permitted public YouTube videos, [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast) is an existing text/timing extraction option. Verify available language, source, and returned content before using the transcript in an editor. Its plain transcript/SRT output is not proof of original TTML style preservation, and no TTML import or style-rendering capability is claimed here. Check the current Store pricing before running any new extraction; repeating ASR will not necessarily recover author-defined visual styling.

Reference: [W3C TTML2 §10.2.44](https://www.w3.org/TR/ttml2/#style-attribute-textEmphasis), including inherited style and the initial `none` value. This is a static instructional example and does not represent a live Actor test or a complete TTML processor.
