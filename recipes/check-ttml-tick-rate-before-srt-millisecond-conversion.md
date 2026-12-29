# Check the TTML tick rate before converting cues to SRT milliseconds

A timing value ending in `t` is a tick count, not inherently milliseconds or video frames. If a caption file is readable but appears hours away from the correct position after conversion, inspect the TTML parameters before paying to transcribe the recording again.

## A worked example

Assume a standalone TTML2 document using media time, with zero reference begin and no wrapper offset or nested timing changes:

```xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:ttp="http://www.w3.org/ns/ttml#parameter"
    ttp:timeBase="media" ttp:tickRate="90000">
  <body><div>
    <p begin="135000t" end="315000t">Example subtitle.</p>
  </div></body>
</tt>
```

Divide the tick count by the applicable tick rate before converting seconds to milliseconds. Here 135000 / 90000 = 1.5 seconds and 315000 / 90000 = 3.5 seconds. Treating those counts directly as milliseconds would place this two-second cue at 135–315 seconds instead.

```srt
1
00:00:01,500 --> 00:00:03,500
Example subtitle.
```

## Determine which rate applies

| Root parameters (media time) | Interpretation | Example |
| --- | --- | --- |
| Explicit tickRate 90000, even with frameRate 25 | 90000 ticks/s | 135000t → 1.500 s |
| No tickRate, frameRate 25 and subFrameRate 2 | 50 ticks/s | 75t → 1.500 s |
| No tickRate or specified frame rate | 1 tick/s | 3t → 3.000 s |

When deriving a rate from frames, apply the effective frame-rate multiplier and sub-frame rate, according to TTML2; retain exact fractions until final rounding. Reject an explicit zero rate. Resolve parent timing and any container/media offset separately: a ten-second reference begin places the first example at 11.500–13.500 s, not 1.500–3.500 s. Other time bases, timed spans, segment wrappers and styling need their own handling.

Preserve the original TTML, compare early and late cues with the same media revision, and check that durations remain positive after millisecond rounding. SRT does not retain every TTML presentation feature.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) supplies optional SRT and timed text for supported podcast inputs when a transcript is missing. An existing accurate TTML file usually needs a conversion, not another recognition job. This is not a claim that TubeText imports TTML. The examples are fictional; 12 arithmetic/parameter checks passed using exact fractions, not a complete parser or live Actor run.

Source: [W3C TTML2 §7.2.10 (tick rate)](https://www.w3.org/TR/ttml2/#parameter-attribute-tickRate), [Appendix I.2 (media time)](https://www.w3.org/TR/ttml2/#time-expression-semantics-media).
