# Verify speaker labels when importing SRT and WebVTT

A subtitle importer can preserve timing without knowing who spoke. Test label and time handling separately using synthetic fixtures before using real calls.

**WebVTT**

```vtt
WEBVTT

00:00:01.000 --> 00:00:03.000
<v Alex>Let's start.</v>

00:00:02.500 --> 00:00:04.000
<v Sam>I have the sample.</v>

00:00:04.000 --> 00:00:05.000
One more thing.
```

**SRT**

```srt
1
00:00:01,000 --> 00:00:03,000
Alex: Let's start.

2
00:00:02,500 --> 00:00:04,000
Sam: I have the sample.

3
00:00:04,000 --> 00:00:05,000
One more thing.
```

Expected: the time pairs are `1.000–3.000`, `2.500–4.000`, and `4.000–5.000` seconds. Preserve the half-second overlap. WebVTT voice spans carry labels per the [format specification](https://www.w3.org/TR/webvtt1/#webvtt-cue-voice-span). The SRT prefix is only a convention agreed for this synthetic exporter: accept known labels in this mode, not every colon. Without that convention retain the original cue text and leave speaker unknown. Never assign Alex or Sam to the unlabeled third cue, even if it immediately follows one of their cues.

Add one negative control, such as `Note: bring the sample`, to ensure an ordinary colon is not parsed as a speaker label. If two voices share a WebVTT cue and have no independent timestamps, preserve each text span and its label, but don't invent a turn boundary inside the cue. Compare input and output on the same fixture. A label preserved from the file is not verified identity.

Static reference only. [Sales Call Coach #5](https://github.com/sujaysun101/sales-call-coach/issues/5) motivates the import case; this does not test or claim support in that project or in TubeText.
