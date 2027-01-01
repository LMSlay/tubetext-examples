# Resolve TTML region padding before flat subtitle export

Text and timecodes can match while the caption layout is wrong. A TTML subtitle may specify internal margins within a region, and the apparent margins may change with writing mode. Do not re-transcribe clear speech to fix a layout error.

## Resolve the geometry before converting

[TTML2](https://www.w3.org/TR/ttml2/), sections 10.2.16 and 10.2.33, distinguishes the outer region size from its inset content rectangle. A defined region's percentage padding uses its own resolved dimensions, not the full video dimensions. Padding is not inherited. The shorthand follows logical flow edges: before, end, after, start. Changing writing direction can therefore change which physical edge gets a given inset. This example uses fixed explicit extents, no border, and no content-dependent sizes.

## Synthetic fixture: one region, two writing modes

Use this invented horizontal text fragment; repeat with the region's writing mode changed to `tbrl` to inspect the geometry independently of text direction. The following is not a real subtitle delivery file:

```xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:tts="http://www.w3.org/ns/ttml#styling"
    xml:lang="en" tts:extent="1600px 1000px">
  <head><layout>
    <region xml:id="r" tts:origin="25% 10%"
            tts:extent="50% 40%" tts:writingMode="lrtb"
            tts:padding="10% 5% 20% 15%"/>
  </layout></head>
  <body><div><p region="r" begin="2s" end="5s">Check the label.</p></div></body>
</tt>
```

The outer region is 800 × 400 logical pixels, starting at (400, 100) in the root coordinate system. The percentage padding calculations are:

| Item | Horizontal lrtb | Vertical tbrl |
|---|---:|---:|
| Top inset | 10% × 400 = 40 | 15% × 400 = 60 |
| Right inset | 5% × 800 = 40 | 10% × 800 = 80 |
| Bottom inset | 20% × 400 = 80 | 5% × 400 = 20 |
| Left inset | 15% × 800 = 120 | 20% × 800 = 160 |
| Content rectangle width | 640 | 560 |
| Content rectangle height | 280 | 320 |
| Content rectangle origin | (520, 140) | (560, 160) |

Both modes keep the outer region fixed. If a converter instead applies the horizontal percentages against the 1600 × 1000 root, the resulting top/right/bottom/left insets would incorrectly become 100/80/200/240; the remaining content area becomes 480 × 100. If it uses CSS-style physical top/right/bottom/left mapping regardless of writing mode, the vertical fixture incorrectly retains the horizontal margins. Neither calculation changes the spoken words.

These are geometric content rectangles, not claims about actual glyphs, line wrapping or pixel-exact rendering. The destination renderer, fonts, overflow and the applicable subtitle profile can change the view. Content-dependent extents, border and padding on other elements require separate resolution; do not apply this fixed-region arithmetic blindly.

## Flat text delivery

A plain SRT export can keep the cue's time and text while losing the region geometry:

```srt
1
00:00:02,000 --> 00:00:05,000
Check the label.
```

That is adequate for a text/timing handoff, not a faithful reproduction of the TTML layout. Preserve the original source or the resolved region and style metadata when visual placement matters. Inspect the rendered result on the actual target player before approving that delivery.

## Acceptance checklist

- [ ] Confirm document extent and coordinate units.
- [ ] Resolve region origin and outer width/height.
- [ ] Resolve the applied writing mode before mapping logical edges.
- [ ] Expand one-, two-, three- or four-component padding shorthand.
- [ ] Use the resolved region as the percentage reference in this fixed-size case.
- [ ] Do not inherit padding from a parent simply because other styles inherit.
- [ ] Account for border when present, avoiding double expansion of outer extent.
- [ ] Separate content rectangle from marks that may overflow it.
- [ ] Verify the same text and 2–5-second timing survive flattening.
- [ ] Mark layout information lost by plain SRT explicitly.
- [ ] Retain original style metadata when downstream placement is a requirement.
- [ ] Review actual wrapping, orientation, and clipping on the destination player.

For an authorized source when you need text and timecodes instead of reconstructing a styled track, [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast) offers caption extraction and optional timed output where supported. It is not presented as a TTML layout converter, renderer, or a tool that guarantees visual equivalence. If the existing source has correct text and timecodes, a layout correction belongs in the conversion workflow.

This is a static geometry and handoff example. No source video, Actor, AI call, TTML presentation processor, or commercial delivery was executed.
