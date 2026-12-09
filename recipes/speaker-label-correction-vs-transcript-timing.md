# Split a subtitle cue when the speaker changes halfway through

A transcript editor may label an entire subtitle cue with one speaker even when a second speaker starts halfway through. A global speaker rename will not fix that cue. Repair this local boundary using the existing timed words or the recording.

### Fictional example

The original cue runs from 12.000 to 16.000 seconds and contains “Can you hear me? Yes, clearly.” A spot-check of the recording puts the end of the first question at 13.600 and the start of the answer at 14.200. Preserve the gap rather than dividing the cue in half by text length.

```vtt
WEBVTT

00:00:12.000 --> 00:00:13.600
<v Host>Can you hear me?</v>

00:00:14.200 --> 00:00:16.000
<v Guest>Yes, clearly.</v>
```

Keep the cue in place if the speaker changes but you cannot establish when. Flag it for review or use a clear two-speaker text layout without claiming more precise seek times. If the voices genuinely overlap, preserve the overlap in your source data rather than forcing the speakers into consecutive intervals just to match this example.

[The WebVTT specification](https://www.w3.org/TR/webvtt1/) describes voice spans and cue timing separately. Voice markup by itself does not split a cue into separately timed blocks. [Soniox documents optional token timing fields](https://docs.soniox.com/sdk/node-SDK/reference/types), for example; verify those fields exist for the specific output you have and spot-check the boundary. Do not manufacture word timing from a segment's outer times alone.

On export, verify both utterances appear once, nearby unchanged cues still line up, and seeking inside the second cue starts at the intended speaker. If the attribution is already correct and only a display name is wrong, use a [speaker rename](transcript-speaker-rename-stable-id.md) instead. For supported public podcast audio, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) documents optional speaker labels and timed exports; that does not establish word-level timing or a cue-editing API in its output.

Static example; no recordings, accounts or paid processing used.
