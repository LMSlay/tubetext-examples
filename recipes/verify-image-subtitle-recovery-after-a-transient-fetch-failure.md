# Verify image subtitles recover after a transient fetch failure

A subtitle image can fail to load during prefetch even though the track and cue timing are valid. Check recovery without seeking away: seeking can clear the cache and hide the original problem.

1. Use an authorized fixture with distinct image cues and known start/end times. Confirm the correct subtitle track and run clean playback first.
2. In a local test harness, make only the first prefetch of one image return a temporary error. Restore the loader before the cue is due. Let playback cross the cue, and record both requests and the first frame on which the cue appears. A successful retry response doesn't prove the image was decoded and painted.
3. Set a retry cap and backoff appropriate to the cue window. Check that a temporary failure is not treated as a cached image, that repeated renders do not start concurrent retries, and that successfully decoded images are reused. Check a persistent failure separately; it should stop at the cap and leave other cues working. Don't expect a cue to flash after its scheduled end.
4. Run the same test with a delayed response and a track switch. Verify that only the active track renders. Then test the delivery browser: inspect the cue before and after its boundaries, and test seek-away-and-back separately.
5. Preserve the approved track. Fix the fetch, cache or render behavior that failed before replacing the subtitles or retranscribing the media.

[Cobia issue #983](https://github.com/getcobia/cobia/issues/983) reports a missing cue after a simulated one-off 503, with playback recovery only after seeking away and back. That report used a local harness, not an end-to-end browser. This is a static QA checklist, not a claim that the reported issue is fixed.

*TubeText*
