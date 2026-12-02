# Keep a WebVTT voice label separate from a name viewers can read

A WebVTT file can identify a speaker without printing that name in the default subtitle display. In the [WebVTT specification](https://www.w3.org/TR/webvtt1/), the `<v ...>` annotation identifies the voice of the enclosed cue text. If a viewer needs to read the name in ordinary playback, make it part of the cue text, too.

### Fictional two-cue check

```vtt
WEBVTT

00:00:02.000 --> 00:00:04.000
<v Host>Welcome back.</v>

00:00:04.200 --> 00:00:07.000
<v Guest>Guest: Thanks for having me.</v>
```

In the first cue, **Host** is an annotation; the display text is “Welcome back.” In the second, **Guest:** is also written in the cue text. A custom player may expose voice labels differently, so inspect the target player rather than assuming its menu or transcript view does the same thing as playback.

- If converting to plain subtitle text, decide explicitly whether to turn a voice annotation into a visible prefix. Do not add that prefix a second time when it is already present.
- Names and times can be wrong even when the file is valid. Spot-check a speaker change and leave unknown identities as generic labels.
- If reliable speaker names and timestamps already exist, start with the existing export. No new speech recognition is required just to add a display label.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) documents optional transcript and speaker-label settings for supported public episodes you are authorized to process. Inspect the actual output before assuming that speaker labels appear as WebVTT voice spans or readable prefixes. TubeText Labs maintains the Actor. No file conversion, audio upload or Actor run was performed for this example.
