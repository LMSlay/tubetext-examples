# Separate TTML region background intervals from text cues before SRT delivery

A subtitle exporter can retain every word and timestamp yet remove a visible part of the source: a background panel that was meant to remain across a pause. A background-only interval is not an untranscribed speech interval.

## Source rules

[W3C TTML2 section 10.2.40](https://www.w3.org/TR/ttml2/#style-attribute-showBackground) defines `tts:showBackground` for regions. It selects whether an already active region paints its background independently of content (`always`, the initial value) or only while active content is selected into it (`whenActive`). It is not inherited. The background may include color or imagery; eligibility to paint does not imply a nontransparent color. The property cannot make an inactive region appear.

[TTML2 region timing](https://www.w3.org/TR/ttml2/#layout-vocabulary-region) independently determines region availability. Resolve references, ancestor timing, content-to-region association and style before checking presentation. Different content profiles may constrain the available options.

## Invented comparison fixture

Assume a media-relative parallel timeline, normal opaque color, no overlap with other regions, no animation, no visibility overrides and an out-of-line region with explicit availability from 1 to 7 seconds. Only the indicated attribute changes between A and B.

~~~xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:tts="http://www.w3.org/ns/ttml#styling"
    xmlns:ttp="http://www.w3.org/ns/ttml#parameter"
    ttp:timeBase="media" xml:lang="en">
  <head><layout>
    <region xml:id="lower" begin="1s" end="7s"
            tts:origin="10% 70%" tts:extent="80% 20%"
            tts:backgroundColor="black" tts:color="white"
            tts:showBackground="always"/>
  </layout></head>
  <body><div timeContainer="par">
    <p region="lower" begin="2s" end="3s">Gate open.</p>
    <p region="lower" begin="5s" end="6s">Gate closed.</p>
  </div></body>
</tt>
~~~

Version B replaces `always` with `whenActive`. Under these stated assumptions, the following intervals are expected (end excluded):

| Media interval | A black panel | B black panel | Visible text in either |
|---|---|---|---|
| 0–1 s | no | no | none |
| 1–2 s | yes | no | none |
| 2–3 s | yes | yes | Gate open. |
| 3–5 s | yes | no | none |
| 5–6 s | yes | yes | Gate closed. |
| 6–7 s | yes | no | none |
| 7–8 s | no | no | none |

A has six seconds of panel eligibility, B two seconds. Both have two seconds of visible cue text; no transcription change is implied by the four-second panel difference. Omitting the property has the same initial behavior as A in this simple fixture. If the color is fully transparent with no image, a panel can be eligible without any visible background.

## A text-only deliverable

For the two versions, this simplified SRT text projection is identical:

~~~srt
1
00:00:02,000 --> 00:00:03,000
Gate open.

2
00:00:05,000 --> 00:00:06,000
Gate closed.
~~~

The result does not reproduce the persistent panel in A. Do not extend the dialogue, fabricate text, insert meaningless blank cue rows or order new speech recognition merely to mimic that visual behavior. Keep the original timed-text source when renderer-specific visual fidelity is required and use the destination format/player's documented style support. If the handoff needs background fidelity, inspect rendered frames at representative points including the silent gap, not just cue CSV equality.

## Handoff checks

- [ ] Retain the original TTML and identify its declared profile.
- [ ] Resolve each referenced region and style.
- [ ] Determine effective region timing independently from cue timing.
- [ ] Read `showBackground` as a region property; account for its initial value.
- [ ] Check background color alpha and whether any image applies.
- [ ] Resolve active content selection rather than assuming nonempty extracted strings establish activity.
- [ ] Evaluate animation, display and visibility separately if present.
- [ ] Sample before the region start, in its leading gap, during text and between cues.
- [ ] Sample the trailing gap and the time immediately at the region end.
- [ ] Compare subtitle text intervals independently against the same source.
- [ ] Do not introduce empty text cues solely to preserve decoration.
- [ ] Document any loss of background timing in plain SRT.
- [ ] Ask for a supported styled output if visual parity is a delivery requirement.
- [ ] Keep any caption recovery work separate from source-style reconstruction.

[TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast) can supply documented caption/transcript fields for eligible sources, including timing when available. A transcription or caption retrieval is not a TTML presentation processor and cannot certify region paint behavior, layout or playback parity. This is a static source-reading example, not a renderer conformance test or an Actor run.
