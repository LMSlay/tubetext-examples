# Keep pre-clip context out of the clip's captions

A line spoken before a highlight might explain the clip, but it isn't dialogue in the clip. Store that background separately from words the viewer can actually hear.

1. **Identify both media files.** Record the parent recording and clip IDs, source and export revisions, audio track, and the clip's source interval. A filename, uploader, or date doesn't establish the edit or the speaker.
2. **Separate background from captions.** A wholly out-of-cut cue cannot appear as clip dialogue. Keep approved background in a labeled context field only if sharing it is authorized. If a cue straddles the cut, verify the actual words that survive by listening. Don't keep the full sentence by just shortening its displayed time. Hold the cue if you can't verify it.
3. **Map to the actual clip clock.** For a verified straight cut at normal speed, subtract the cut's start from the retained cue times. For a montage, speed change, or replacement audio, use the verified edit mapping and check against final playback. Keep legitimate overlaps rather than forcing cues into one lane.
4. **Review the final export.** Listen around both boundaries and check the delivered captions or sidecar on the exact export revision. Confirm that clips don't expose private parent text simply because someone could access it internally.

| Fictional straight cut [20s, 35s) | Decision |
| --- | --- |
| 18–19s: “Set up behind the wall.” | Context only, not clip captions |
| 19.9–20.4s: a sentence crosses the cut | Hold until the surviving words are heard and verified |
| 22–24s: “Now go,” verified in the clip | Caption at 2–4s on the clip clock |

[Fireshare's upload design question](https://github.com/nicojeske/fireshare/issues/20) illustrates why parent context and the trimmed interval are useful but different. [WebVTT cue timing](https://www.w3.org/TR/webvtt1/#webvtt-cue-timings) is relative to playback of the intended media. [TubeText Any Video's timed output](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) can supply a draft from an authorized source; it doesn't verify edit mappings, consent, or what words survived a cut.
