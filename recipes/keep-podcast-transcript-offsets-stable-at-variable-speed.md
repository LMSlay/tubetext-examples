# Keep transcript seek times accurate at different podcast playback speeds

A transcript link points to a position in the recording, not to the amount of time a listener has spent playing it. Changing playback to 1.5× should change the estimate of **listening time left**, not where a quoted passage starts.

1. Save cue start and end in media time against the exact recording revision. Seek to the saved start on the same media timeline at every playback rate. [WebVTT](https://www.w3.org/TR/webvtt/#webvtt-cue-timings) defines cue timing as media offsets; don't divide stored cue times by speed.
2. Verify the player's duration and current media position. With constant positive playback speed and no skip-silence, pauses or inserts, estimated listening time left is `max(0, duration - position) / rate`. Recompute after a seek or speed change; a paused position can still show a labeled **at this speed** estimate, not a finish time. Unknown duration, unbounded streams or invalid rates should show no estimate. [HTML media playback](https://html.spec.whatwg.org/multipage/media.html#dom-media-playbackrate) distinguishes the rate from the media position.
3. If the episode itself was replaced or edited, recheck the audio revision instead. A new edit can change the cue positions; playback speed alone doesn't. When chapters skip or ad insertion changes the audible timeline, label the estimate accordingly and verify the actual playback destination.

| Fictional test: 80 s recording, quote at 50 s, currently at 20 s | Seek target | Listening left before seeking |
| --- | ---: | ---: |
| 1× | 50 s | 60 s |
| 1.5× | 50 s | 40 s |
| 0.75× | 50 s | 80 s |
| At 1.5×, pause and scrub to 65 s | 50 s | 10 s at this speed |
| Duration unavailable | Existing verified cue remains at 50 s | Unknown |

[better-podcasts #118](https://github.com/johnymontana/better-podcasts/issues/118) illustrates the confusion. This checklist covers transcript QA, not a change to its player. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) exports timestamps for supported authorized sources; use the matching episode revision, not a rate-adjusted ETA, for citations. No playback engine or Actor ran for this example.
