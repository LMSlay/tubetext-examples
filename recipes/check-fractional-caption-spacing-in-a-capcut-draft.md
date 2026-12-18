# Check fractional caption spacing in a CapCut draft

If your subtitle times and text look right but spacing changes disappear, check the draft builder before regenerating subtitles. A builder can accept your requested decimal and still round it before the editor ever sees the draft.

## Isolate the field

1. Keep one approved cue's text and time range identical across three drafts. Use a two-line cue and keep the font, font size, playback resolution, and editor version fixed.
2. In the first pass, set only letter spacing to `0`, `0.9`, and `-0.9`. In a separate pass, do the same for line spacing. Record validation errors instead of treating rejected input as zero. Add `1.9` as a control for an implementation that truncates.
3. Compare the submitted values, the spacing properties for that cue in the saved draft, and the rendered caption. Inspect the already exported draft; don't edit it or rerun speech recognition just to test placement.

## What the sample adapter does

The [capcut-mate API schema](https://github.com/Hommy-master/capcut-mate/blob/main/src/schemas/add_captions.py#L63-L64) declares both values as optional floats. In the reported path, [style construction](https://github.com/Hommy-master/capcut-mate/blob/main/src/service/add_captions.py#L718-L719) calls Python `int()` before the [serializer](https://github.com/Hommy-master/capcut-mate/blob/main/src/pyJianYingDraft/text_segment.py#L946-L949) scales them. The resulting values from that code path are:

| API input | Integer handed to the serializer | Letter property | Line property |
| ---: | ---: | ---: | ---: |
| 0 | 0 | 0.00 | 0.02 |
| +0.9 | 0 | 0.00 | 0.02 |
| −0.9 | 0 | 0.00 | 0.02 |
| +1.9 | 1 | 0.05 | 0.07 |

These are the adapter's serialized numbers, not pixels, editor UI values, or proof of what any particular app version renders. [The reporter's issue](https://github.com/Hommy-master/capcut-mate/issues/75) is about a draft-building path, not a defect verified in CapCut itself.

- If the request values differ but the draft properties match, diagnose the builder's rounding or validation first.
- If the draft properties differ but the render doesn't, record the exact editor build and template and compare in that target renderer.
- If timing or words differ, remove that confounder before comparing spacing. Keep the approved transcript or SRT separately and use the draft style only for layout.

If you need timestamped source text before layout, [TubeText's YouTube transcript Actor](https://apify.com/tubetext/youtube-transcript-fast) is an extraction option for supported inputs. It does not edit CapCut drafts or preserve their style properties.
