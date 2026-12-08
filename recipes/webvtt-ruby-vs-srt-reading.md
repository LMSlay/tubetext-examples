# Keep pronunciation guides readable when converting WebVTT to SRT

A Japanese WebVTT cue can mark a word and its reading separately using `<ruby>` and `<rt>`. Checking only that cue times survived conversion won't catch a reading that was appended to the word in the exported subtitle.

## Reproduce it with two cues

Save this as UTF-8 `test.vtt`:

```vtt
WEBVTT

00:00:01.000 --> 00:00:02.500
駅で<ruby>東京<rt>とうきょう</rt></ruby>を案内。

00:00:03.000 --> 00:00:04.000
次の電車です。
```

Run `ffmpeg -i test.vtt test.srt`. In a local FFmpeg 7.1.5 check, both start and end times matched after accounting for the SRT comma separator. The first cue became `駅で東京とうきょうを案内。`: the reading survived as adjacent text, but the relationship between `東京` and `とうきょう` was lost. The second cue stayed unchanged. This describes the tested converter, not every editor or subtitle player.

## Pick an export that suits the reader

- For a web player that renders ruby, keep the original VTT intact. Test that the reading appears as an annotation in the actual player.
- For an SRT reading copy that needs pronunciation, explicitly write `駅で東京（とうきょう）を案内。` before final export, and keep the cue's timestamps. For plain prose without readings, the corresponding copy is `駅で東京を案内。`.
- When automating the export, process ruby markup before stripping tags. A generic tag stripper can leave the same run-together text as the conversion above. Keep the original and compare cue count, time ranges and representative text on import.

See the [W3C WebVTT cue text specification](https://www.w3.org/TR/webvtt1/#webvtt-cue-ruby-span). If you already exported subtitles with [TubeText Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast), use this check on any separately sourced VTT or downstream conversion that carries ruby. The Actor documents SRT output; this example does not establish that it emits or preserves ruby markup. No live video or Actor was run.
