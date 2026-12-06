# A long YouTube video has no captions: check the fallback limit before retrying

I maintain TubeText. These example durations are fictional. No video or Actor run was tested.

When a video has a usable caption track, retrieving that track and transcribing audio with AI are different paths. Turning on AI fallback does not make every length eligible. The [TubeText YouTube Transcript Fast input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents `maxAiMinutesPerVideo` with a 15-minute default and a maximum of 180. Longer videos are **skipped** by the AI path. The limit isn't a request to transcribe the first 15 minutes.

| Video duration | Caption state | What the default fallback limit means |
| --- | --- | --- |
| 12 minutes | No usable captions | Within the default duration limit; not a guarantee of a transcript |
| 41 minutes | No usable captions | Over the 15-minute default; raising the limit, within its documented range, may make it eligible |
| 231 minutes | No usable captions | Over the documented maximum; don't keep retrying the whole URL with this fallback |
| 231 minutes | Usable captions already exist | Check that track and its coverage separately; the AI duration limit doesn't establish how much caption text exists |

Before paying for a retry, check the video identity, the caption state, the actual input settings on the last run, and its returned status. If you need full coverage, compare the first and last useful cue against the intended portion of the recording. The last cue alone cannot rule out gaps. If the source is your own and you elect to use separate chunks with a suitable transcriber, keep each chunk's start offset on the original recording along with the returned cue times. Don't stitch chunks together as if each started at zero in the complete video.

Check [current pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) before enabling or raising fallback. AI is billed per started minute when a transcript is delivered according to the product documentation; that does not remove any applicable Actor Start or platform charges. See also [why AI fallback need not replace an existing caption track](youtube-auto-caption-quality-vs-fallback.md).
