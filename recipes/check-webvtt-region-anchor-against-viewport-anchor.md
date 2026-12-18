# Check whether a player honors the WebVTT viewport anchor

If changing `viewportanchor` doesn't move your captions, test the region placement before re-exporting the transcript. The timecodes and text can be correct even when a player positions or ignores the box differently.

## Make a one-variable test

Save the following as `left.vtt`, then make `right.vtt` with only `viewportanchor:20%,80%` changed to `viewportanchor:70%,80%`. Load each as a separate track in the player and delivery pipeline you actually use, on the same video. Enable one track at a time, pause at 2 seconds, and record the region's position at the same viewport size.

```vtt
WEBVTT

REGION
id:qa
width:25%
lines:2
regionanchor:0%,100%
viewportanchor:20%,80%

00:00:01.000 --> 00:00:04.000 region:qa
Same caption, same time.
```

- `regionanchor` selects a point **inside the caption box**; here, its bottom-left corner.
- `viewportanchor` selects the point **inside the video viewport** where that corner should sit. With a 25%-wide box and a 0% horizontal region anchor, the intended left edge is at 20% in the first fixture and 70% in the second.
- As a second control, leave `viewportanchor` at 70% horizontally and change the horizontal `regionanchor` to 50%. The intended left edge becomes 57.5%: 70% minus half of the 25%-wide box.

## Interpret the observation

| What you observe | What to check next |
| --- | --- |
| Box moves and the cue text/times stay fixed | The target honors the fixture's anchor distinction. Keep the same cue data. |
| Caption appears in both tracks, but the box doesn't move | Inspect the **delivered** VTT for the REGION block and `region:qa`. If both survive, note the exact player/version and mode; this alone does not prove a particular implementation defect. |
| Neither track displays the test cue | Check that caption selection works and the synchronized control cue displays in a plain VTT without the region before diagnosing anchors. |

The [W3C definitions](https://www.w3.org/TR/webvtt1/#webvtt-region-viewport-anchor) distinguish these points. [W3C issue #559](https://github.com/w3c/webvtt/issues/559) reports that [one branch of the draft positioning algorithm](https://github.com/w3c/webvtt/blob/064802512ff9d8cd22dea4aea2cd1508aa2cc679/index.bs#L4218-L4226) reads the region anchor for both positions. That source discrepancy is not proof that your player uses that branch or has the reported behavior. This is a static diagnostic fixture, not a player test or a compatibility claim.

If you need replacement timecoded text rather than a placement fix, [TubeText's YouTube Transcript & Subtitles Actor](https://apify.com/tubetext/youtube-transcript-fast) is a separate extraction step. Check its input and pricing first; it doesn't repair your player's region rendering.
