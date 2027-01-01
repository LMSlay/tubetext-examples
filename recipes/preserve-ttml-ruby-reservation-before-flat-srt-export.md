# Preserve TTML ruby-space reservation before exporting a flat SRT

A caption may contain no pronunciation annotation but still reserve layout space for one. Removing the reservation can change line placement even though all words and cue times survive. This matters when Japanese captions alternate between annotated and unannotated text.

## What the timed-text specification says

In [W3C TTML2, section 10.2.38](https://www.w3.org/TR/ttml2/#style-attribute-rubyReserve), `tts:rubyReserve` controls extra space along the block-progression direction. It is inherited and applies to paragraphs. Its initial value is `none`. It may reserve space even for a paragraph with no actual ruby annotation, so text placement can remain more consistent over time.

The direction matters: before and after describe sides in the writing mode, not always top and bottom on the screen. For `both`, apply both sides to every affected line. For `outside`, a one-line block gets both sides; in a multiline block, the first line receives before and all subsequent lines receive after. The standard also allows the renderer to adjust space further for actual annotation content. A length expresses a hypothetical ruby font size from which the used leading is determined, not necessarily an exact added pixel displacement. Percentages refer to the paragraph font size. If the length is omitted, the hypothetical annotation inherits its font size according to TTML's ruby font-size semantics; don't assume zero.

The [IMSC Text Profile](https://www.w3.org/TR/ttml-imsc/) enumerates supported features and constraints for a specific delivery profile. Confirm the declared profile/version and recipient tool support rather than assuming every TTML2 feature renders in every player.

## Small invented fragments

These are illustrative paragraph fragments, not a full validated TTML document. Assume a TTML namespace setup, Japanese language metadata and a 40px paragraph font for the percentage example.

```xml
<p begin="00:00:01.000" end="00:00:04.000"
   tts:fontSize="40px" tts:rubyReserve="before 25%">駅の前です<br/>次の案内です</p>
<p begin="00:00:04.000" end="00:00:07.000"
   tts:fontSize="40px" tts:rubyReserve="none">駅の前です<br/>次の案内です</p>
```

Both contain the same two explicit text lines. The first requests a before-side reservation at a hypothetical ruby font size of 40 × 25% = 10px even though no ruby text is present. The second does not request a reservation. This calculation does not predict the exact spacing or output pixels; line-height, fonts and renderer behavior matter.

For a simplified block with two rendered lines (assume no additional wrapping), the side-selection table is:

| Reservation | Line 1 | Line 2 |
|---|---|---|
| none | neither | neither |
| before | before | before |
| after | after | after |
| both | before and after | before and after |
| outside | before | after |

With a three-line rendered block, the outside mode selects before for line 1 and after for lines 2 and 3. With a single rendered line, it selects both. When real ruby text is present, do not assume the reserve alone fixes overlap; compare an actual presentation using an appropriate renderer. Reserve is distinct from `tts:rubyPosition` and the association of base text with reading annotations.

## A reading copy is not the layout master

Flattening the two fragments gives the following plain-subtitle illustration:

```srt
1
00:00:01,000 --> 00:00:04,000
駅の前です
次の案内です

2
00:00:04,000 --> 00:00:07,000
駅の前です
次の案内です
```

The text and times may be correct while the reserve difference is irretrievably lost in this reading copy. Do not inject fake spaces, empty captions, altered start/end times, or extra line breaks to simulate the layout. Retain the source TTML with the styling, resolved style provenance, region/writing mode and ruby associations. If annotations are actually present, decide with the recipient whether the reading copy requires a separate reading note; avoid duplicating the annotations as spoken words.

[TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast) documents plain text, optional timestamped segments and SRT output for available captions or supported transcription. These can help check readable text and times from authorized sources, but are not evidence of original TTML styling, ruby reserve, character layout, broadcast profile conformance or visual fidelity. Preserve any supplied source subtitle master; don't replace it with a newly transcribed copy. Check the current run pricing and fallback behavior before an actual request.

## Static acceptance checklist

1. Parse the two fragments' text and cue boundaries without changing them.
2. Recognize the first paragraph's reservation even though it has no ruby.
3. Identify 25% of 40px as a hypothetical font size of 10px, not a measured position.
4. Resolve missing explicit reserve through inheritance before defaulting to none.
5. Before and after select different sides of each affected line.
6. Both selects both sides of each affected line.
7. Outside on one line selects both sides.
8. Outside on two lines selects before then after.
9. Outside on three lines selects before, after, after.
10. Negative specified length is invalid under the TTML rule.
11. An omitted length is not automatically zero.
12. Do not equate logical block sides with physical top/bottom in vertical writing.
13. Correct flat SRT text/times do not demonstrate the reservation was preserved.
14. Actual annotation fit and screen layout require a recipient-specific visual check; no renderer, profile validation, media/Actor run or delivery was executed for this example.

The goal is to preserve the authoritative styled source while using the flat subtitle as a readable derivative.
