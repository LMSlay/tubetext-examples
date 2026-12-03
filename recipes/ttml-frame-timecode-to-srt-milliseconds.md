# Check the TTML frame rate before converting cues to SRT

A TTML file can express cue positions in frames. Dividing by a nominal 30 fps when the file specifies 30 × 1000/1001 fps puts the cue early. If the drift increases farther into the video, check the time units before re-transcribing the audio.

## Convert two frame offsets

The fictional file declares media time, `ttp:frameRate="30"` and `ttp:frameRateMultiplier="1000 1001"`. Assume a media origin of zero, with no additional parent timing offsets. Its cue begins at `18000f` and ends at `18060f`. In this case, divide the frame offsets by the effective rate **30000/1001**, keeping the fraction until you render milliseconds.

| Offset | Wrong: divide by 30 | Correct: divide by 30000/1001 |
| --- | ---: | ---: |
| 18000f | 600.000 s | 600.600 s |
| 18060f | 602.000 s | 602.602 s |

The cue in SRT becomes:

```srt
1
00:10:00,600 --> 00:10:02,602
Example subtitle.
```

That 600 ms start error at ten minutes is a frame-rate calculation difference, not evidence that speech recognition missed a line.

- Read the original file's time base and units. The `f` suffix marks a frame offset here; ticks, decimal seconds, nested timing and SMPTE/drop-frame clocks are not covered by this calculation. Don't paste this arithmetic over a complete TTML parser.
- Keep the TTML original; an SRT derivative won't preserve all styling, layout or metadata. Verify an early and a late cue against the same video cut. If a cue error stays constant rather than growing, check the media origin or the edit before changing the frame rate.
- [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) offers timed exports for supported sources, but a good existing transcript generally only needs conversion or a timing fix. This is not a claim of TTML import support, and no Actor ran. The two fictional offsets were checked using exact fractional arithmetic.

Source: [W3C TTML2 timing and media-time semantics](https://www.w3.org/TR/ttml2/).
