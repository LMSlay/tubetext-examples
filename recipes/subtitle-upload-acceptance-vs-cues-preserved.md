# Check which subtitle cues survived an accepted upload

A successful upload can mean the file was received, not that every cue was accepted. For a managed video library, check file acceptance, parsed cue count, and the saved track separately. This example is generic and does not assume how a particular app handles invalid files.

### Three-cue test for an uploader

Use a short, synthetic WebVTT file. Keep the IDs unique so you can spot the missing cue rather than trusting the total alone.

```vtt
WEBVTT

c1
00:00:01.000 --> 00:00:02.500
The first line.

c2
00:00:05.200 --> 00:00:05.100
This cue ends before it begins.

c3
00:00:06.000 --> 00:00:07.400
The third line.
```

The [WebVTT cue requirements](https://www.w3.org/TR/webvtt1/#webvtt-cue-timings) require the end to be later than the start. This fixture has three submitted cues and only two pass that check: **c1 and c3**. A strict uploader may reject the file; a permissive one may accept it and skip c2. A received-file or success label alone cannot distinguish these outcomes.

For a real upload, check the file's **bytes** against the documented limit, then confirm the language and whether the action replaces an existing track. Compare cue IDs or timestamp/text pairs with the saved/exported track and spot-check playback at the missing time. Keep the previous track until you've verified the replacement. If you correct c2, check the source timing first; don't swap its endpoints or retranscribe blindly just because parsing failed.

The two-valid-cue result was checked using the fixture's integer milliseconds only. No Shopware installation, live upload, media or Actor run was used.
