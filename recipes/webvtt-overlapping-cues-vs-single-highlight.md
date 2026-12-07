# Keep both active subtitle cues when two speakers overlap

A transcript panel that highlights only the first active cue can hide a second speaker. A cue list is not always one row per instant: [the WebVTT specification](https://www.w3.org/TR/webvtt1/) permits overlapping caption cues, and [the HTML media specification](https://html.spec.whatwg.org/multipage/media.html#text-track-api) exposes all active cues in a text track.

## Fictional subtitle track

```vtt
WEBVTT

host
00:00:01.000 --> 00:00:04.000
<v Host>Is the sample ready?</v>

guest
00:00:03.000 --> 00:00:06.000
<v Guest>Yes, let me show you.</v>
```

At 2.5 seconds only `host` is active. At 3.5 seconds highlight **both** transcript rows. At 4.5 seconds only `guest` is active. At 6.5 seconds clear highlights without hiding the underlying transcript. Seek directly to 3.5 seconds from later in the clip and check the same result, rather than relying on a new event for every cue crossed.

Keep the original cue IDs and times. If a visual design can show only one badge, make the selection a UI rule (for example the earliest active cue) rather than deleting the other row. Inspect both boundaries before deciding whether text is genuinely duplicated. Matching time ranges alone aren't duplicate text.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) documents an optional WebVTT export for supported podcast sources. A VTT file and a web player's highlight behavior are separate; the example doesn't claim that this Actor always emits distinct overlapping speakers or that it configures a player. TubeText Labs maintains the Actor. Static example, no browser or Actor run.
