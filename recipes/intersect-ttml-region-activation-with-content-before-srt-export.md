# Intersect TTML region activation with content before SRT export

Correct paragraph timestamps do not always mean the words are visible for their entire interval. A TTML caption can target a region with a separate period of availability. A text-only export that ignores the region can introduce premature or lingering captions, even when transcription is accurate.

## Source rule

[TTML2 section 11.1.2 (region)](https://www.w3.org/TR/ttml2/#layout-vocabulary-region) permits timing on an out-of-line region defined in the layout. Its resolved interval bounds presentation of the associated content. An inactive region produces no visible rendering. By contrast an inline region derives timing from its parent content element, and independently supplied timing on that inline region is not used. The [TTML2 section 11.3.1.3 presentation processing rules](https://www.w3.org/TR/ttml2/) explain why text extraction alone does not establish what a viewer sees. Check the actual source profile; not every TTML profile or target player supports the same features.

## Fictional test fixture

Assume media time beginning at zero, parallel timing, a layout with zero start offset, no other style/animation effects, and explicitly assigned non-overlapping caption regions. In this synthetic TTML2 example:

~~~xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:tts="http://www.w3.org/ns/ttml#styling"
    xmlns:ttp="http://www.w3.org/ns/ttml#parameter"
    ttp:timeBase="media" xml:lang="en">
  <head><layout>
    <region xml:id="lower" begin="2s" end="5s"
            tts:origin="10% 70%" tts:extent="80% 20%"/>
    <region xml:id="upper" begin="0s" end="8s"
            tts:origin="10% 10%" tts:extent="80% 20%"/>
  </layout></head>
  <body><div timeContainer="par">
    <p region="lower" begin="1s" end="3s">Label A</p>
    <p region="lower" begin="4s" end="6s">Label B</p>
    <p region="lower" begin="6s" end="7s">Label C</p>
    <p region="upper" begin="7s" end="8s">Label D</p>
  </div></body>
</tt>
~~~

For these simple out-of-line regions, the display interval is the intersection of resolved content and region intervals. An empty intersection produces no visible cue. Use half-open intervals (start included, end excluded).

| Text | Content | Assigned region active | Expected visible interval |
|---|---|---|---|
| A | [1,3) | [2,5) | [2,3) |
| B | [4,6) | [2,5) | [4,5) |
| C | [6,7) | [2,5) | empty |
| D | [7,8) | [0,8) | [7,8) |

A plain SRT approximation of the visible text, not of positioning, is:

~~~srt
1
00:00:02,000 --> 00:00:03,000
Label A

2
00:00:04,000 --> 00:00:05,000
Label B

3
00:00:07,000 --> 00:00:08,000
Label D
~~~

Do not render Label C simply because it exists in the XML. Do not clip Label D to the lower region's end. Do not remove C from an archival reading transcript automatically: a display omission says nothing about whether speech exists in the actual audio.

## Acceptance checks

- Retain the original TTML, selected media version and the profile/time base. Resolve layout and content timing and region associations before intersecting intervals.
- Check the output immediately before, at, and after expected region activation/deactivation boundaries. Independent region association matters; do not apply a single global crop.
- If the original has a timed region change, inline regions, conditionals, timed spans, or overlapping lines, resolve those with a conforming renderer rather than assuming this simplified fixture is general.
- Compare the actual destination playback. A text-only SRT file cannot preserve arbitrary coordinates, style, background or simultaneous region presentation. If fidelity is required, keep the timed master. New ASR will not correct a known region conversion issue.

For authorized YouTube sources, the [TubeText YouTube Transcript API input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) offers optional `includeSegments`, `includeSrt` and `includeTimestampedText`. These are transcript derivatives rather than TTML region rendering or import support, and AI fallback can incur minute charges when used. A valid source caption should be evaluated before spending on retranscription.

This is a static synthetic interval checklist, not a live Actor run, TTML player conformance test, or proof of caption accuracy. No external media was used.
