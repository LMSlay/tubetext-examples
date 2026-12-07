# Preserve literal angle brackets when exporting transcript text to WebVTT

If a programming tutorial says “type the `<v Test>` tag,” its caption should show the tag. In WebVTT cue text, that same spelling can be interpreted as voice markup and disappear from the visible words.

[WebVTT caption cue syntax](https://www.w3.org/TR/webvtt1/#webvtt-cue-text) distinguishes voice spans from character references. Decide whether the input is **plain transcript text** or **already authored WebVTT markup** before exporting. An intentional voice annotation should stay markup; an angle bracket spoken or shown as code should be represented as text.

## Synthetic conversion check

Save this fictional clip as `literal.vtt`:

```vtt
WEBVTT

00:00.000 --> 00:01.000
Say <v Test>now</v> and A&B

00:01.000 --> 00:02.000
Say &lt;v Test&gt;now&lt;/v&gt; and A&amp;B

00:02.000 --> 00:03.000
Say &amp;lt;v Test&amp;gt;now&amp;lt;/v&amp;gt; and A&amp;amp;B
```

Run `ffmpeg -i literal.vtt literal.srt` with a new output filename. In the test with FFmpeg 7.1.5, cue 1 lost the voice tags from the visible text; cue 2 preserved the requested literal tags and `A&B`. Cue 3 produced visible escape spellings such as `&lt;` and `&amp;`. All three timing intervals stayed the same. Check the final output in the player you deliver to; this conversion is not a browser compatibility test.

For a **plain-text** payload, replace literal `&` first, then literal `<` and `>` with the corresponding character references, exactly once. Do not apply that operation a second time to an authored cue, and don't run it on the full file with its headers and timing lines. Keep the raw transcript separately so export can be repeated from the original, not from yesterday's escaped payload.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) provides timed transcript text and can export optional SRT. This example is about creating WebVTT downstream from plain text. It does not claim the Actor generates these WebVTT cues or that all players behave like FFmpeg. No video, real transcript, or Actor run was used.
