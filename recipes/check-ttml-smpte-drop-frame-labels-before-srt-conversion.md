# Check TTML SMPTE drop-frame labels before SRT conversion

An editor may see a jump from frame label 29 to 02 at a minute boundary. In NTSC drop-frame timecode that can be expected: certain labels are omitted from the count, not necessarily frames from the video. Correct subtitle text should not be re-transcribed just because a timecode counter skips numbers.

## Identify the source clock first

[W3C TTML2, sections 7.2.4 and 7.2.7 and Annex I.3](https://www.w3.org/TR/ttml2/#parameter-attribute-dropMode) distinguishes SMPTE drop-mode and marker-mode semantics. For the example below the root has:

- `ttp:timeBase="smpte"`
- `ttp:markerMode="continuous"`
- `ttp:dropMode="dropNTSC"`
- `ttp:frameRate="30"` and `ttp:frameRateMultiplier="1000 1001"`

For this particular clock, the minute boundary omits labels 00 and 01 except in minutes divisible by ten. The physical rate remains 30000/1001 frames per second. In TTML, do not infer the drop mode merely from the punctuation used in a timecode display elsewhere.

**Scope:** the examples use a continuous, ordinary forward clock starting at zero, with no subframes, parent timing offsets, edits or wrapper offsets. For discontinuous marker mode (also the TTML default if unspecified), marker labels alone do not establish elapsed media time. Obtain the media marker mapping rather than applying the arithmetic below. Different nominal rates, dropPAL and media time require their own rules.

## Validate the label, then convert

For a valid hour/minute/second/frame label, the elapsed frame count in this simplified clock is the nominal position minus the number of skipped labels. With total minutes `m = 60 × hours + minutes`, the adjustment is `2 × (m − floor(m/10))`. Divide the resulting frame count by 30000/1001, retaining exact fractions until the final millisecond rounding.

| TTML label | Actual frame count since zero | Elapsed time, nearest ms |
|---|---:|---:|
| 00:00:59:29 | 1,799 | 60.027 s |
| 00:01:00:00 | invalid label | reject |
| 00:01:00:01 | invalid label | reject |
| 00:01:00:02 | 1,800 | 60.060 s |
| 00:10:00:00 | 17,982 | 599.999 s |
| 01:00:00:00 | 107,892 | 3,599.996 s |

The first and fourth table rows denote valid labels at consecutive physical frame positions, about 33.367 ms apart. Treating the latter as nominal position 1,802 instead of 1,800 adds two frames of timing error. At the one-hour label, forgetting the drop adjustment produces 108,000 nominal frames / (30000/1001) = 3,603.600 s, about 3.604 s late. Those are synthetic timing errors, not evidence of missing speech.

A cue beginning at `00:01:00:02` and ending at `00:01:01:02` in this simplified clock becomes:

```srt
1
00:01:00,060 --> 00:01:01,061
Example subtitle.
```

Check the actual video and source timecode at the start, a minute boundary and a distant cue. A nonzero timecode origin needs an appropriate media mapping. Preserve the source TTML, including timing, language and presentation data; SRT is a reduced derivative. Do not silently normalize invalid labels into valid ones.

## Conversion versus transcription

[TubeText Any Video & Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript) documents timestamped transcripts, SRT and WebVTT for supported authorized media. It is not a documented importer or validator for SMPTE TTML. If the source words are already correct, validate and convert their timeline first. The arithmetic above is static and was checked locally with exact fractions; no Actor run, real media rendering, or complete TTML parser was tested.
