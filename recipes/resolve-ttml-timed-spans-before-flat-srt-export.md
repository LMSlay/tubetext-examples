# Resolve TTML timed spans before exporting a flat SRT cue

A TTML paragraph can have timed child spans. Reading all descendant text at the paragraph's start may display words (or sound cues) before they are supposed to be visible, while flattening only one child may remove text that should persist. This is a source-format conversion problem, not inherently a speech-recognition error.

The W3C [TTML2 Recommendation](https://www.w3.org/TR/ttml2/) defines timing, time containment and active intervals. Its common caption examples include progressive text appearance using timed spans. Resolve the source element timing under the actual document time base, parent timing and container rules before converting.

## Static media-time fixture

Assume a zero-offset ancestor, media-time seconds, parallel containment, no style/animation overrides and simple left-to-right text. The following original synthetic fragment uses explicit local span intervals. The line breaks outside the paragraph are XML formatting only.

~~~xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:ttp="http://www.w3.org/ns/ttml#parameter"
    ttp:timeBase="media" xml:lang="en">
  <body>
    <div timeContainer="par">
      <p begin="10s" end="14s" timeContainer="par" xml:space="preserve"><span begin="0s" end="4s">Open</span><span begin="1s" end="4s"> the lid</span><span begin="2s" end="3s"> [click]</span></p>
    </div>
  </body>
</tt>
~~~

After resolving the parent's 10-second offset, the child intervals are [10,14), [11,14), and [12,13). A half-open interval includes its start and excludes its end.

| Media interval | Active text |
|---|---|
| [10,11) | Open |
| [11,12) | Open the lid |
| [12,13) | Open the lid [click] |
| [13,14) | Open the lid |
| At 14 or later | None from this paragraph |

If you need a basic SRT approximation that preserves these changes in text visibility, emit non-overlapping cues when the active text changes:

~~~srt
1
00:00:10,000 --> 00:00:11,000
Open

2
00:00:11,000 --> 00:00:12,000
Open the lid

3
00:00:12,000 --> 00:00:13,000
Open the lid [click]

4
00:00:13,000 --> 00:00:14,000
Open the lid
~~~

The sound cue persists for one second, not the entire four seconds. A single cue reading "Open the lid [click]" at 10 seconds would shift the appearance of the later words and sound cue. A transcript assembled by concatenating each of these four display states would repeat the same words; distinguish a reading transcript from a timeline of visible caption states.

## Conversion checks

1. Confirm time base, frame/tick rates, and external media offset. Resolve sequential vs parallel containers and clip child intervals to valid ancestor intervals, not simply add raw times in arbitrary TTML.
2. Identify every boundary at which visible content changes. Resolve inherited styles, space handling, region placement and nested spans according to the source format; the fixture only models explicit text intervals.
3. Generate the visible display state for each interval, omitting empty states. Coalesce adjacent identical states only if it does not remove other meaningful source cues or styling.
4. Preserve meaningful sounds and speaker references, but don't infer them from silent text or invent timing. Keep the original TTML and compare playback at transitions, especially just before and after a span's ending time.
5. SRT cannot represent all positioning, styling, ruby, animation, roll-up or word-highlight behavior. When precision or accessibility requires the original presentation, retain a TTML-capable workflow rather than promising lossless SRT.

## Where TubeText fits

[TubeText YouTube Transcript & Subtitles API](https://apify.com/tubetext/youtube-transcript-fast) supports video/playlist/channel inputs and text, timestamped segments, or SRT from supported caption sources; AI fallback is optional and billed separately when used. If an existing authorized TTML file is available, preserve and validate that timed source first. TubeText's transcript output is not a general TTML parser, a validator of timed spans, or evidence of frame-accurate forced alignment. Do not rerun transcription just to repair a known conversion defect in a valid caption file.

This is a synthetic text-visibility fixture, not a live Actor run, complete caption-format converter, or player conformance test. Use caption files you are authorized to edit.
