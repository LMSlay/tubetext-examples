# Fix a podcast transcript cue that crosses a newly inserted ad

After a fixed ad is inserted into an existing audio file, cues before the splice keep their times and cues wholly after it move by the **net change in audio duration**. A cue that crosses the splice needs separate attention: shifting it whole makes one side late or leaves the old words on screen during the ad.

## Worked example: one 30-second insertion

The new file inserts an ad at `00:05:00.000`, at a verified pause between two sentences. No other audio is removed or moved.

| Before | After |
| --- | --- |
| Cue starts 04:58.000: “That is the old process.” | 04:58.000–04:59.700, same words. |
| Same original cue includes “Now here is the shortcut.” Speech begins at 05:00.250 and ends at 05:02.000. | Separate cue at 05:30.250–05:32.000. |
| Next chapter begins 05:10.000. | Chapter starts 05:40.000. Chapters and transcript cues are checked separately. |

The first sentence's actual end and the second sentence's start come from listening to this fictional source. If your export only gives outer cue times, do not guess an internal split from character count. Listen around the join or use verified word timings. Caption the new material separately if a complete transcript is required; do not stretch the original speech across the new ad.

For replacement rather than insertion, measure the net duration change. If 8 seconds were removed and 30 added, wholly later cues shift 22 seconds, but cues over deleted or replaced audio must be checked against the new edit. Keep the original audio, cue file and chapter file together as a rollback set. Verify one cue before, both splice boundaries, and a later chapter in the delivered audio, not merely in an edit preview.

[WebVTT defines each cue's own start and end](https://www.w3.org/TR/webvtt1/). [Apple's chapter instructions](https://podcasters.apple.com/support/5482-using-chapters-on-apple-podcasts) distinguish audio versions; its [transcript guidance](https://podcasters.apple.com/support/5316-transcripts-on-apple-podcasts) also notes that dynamically changed audio can hide some transcript segments. The fixed edit above does not predict what a dynamically personalized player will show.

For managing which version to cite, see [the three-anchor audio revision check](podcast-transcript-audio-version-timestamps.md). [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is for supported, authorized source audio if a matching transcript must be generated. It is not an ad detection or automatic retiming tool. Fictional example only; no media or Actor run tested.
