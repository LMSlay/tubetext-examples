# Verify phrase captions in the final video when word timings are present

A correct subtitle file does not guarantee a readable burn-in. An editor may export the whole cue to SRT but show each word separately in the video when word timings are available. Treat the video and the selectable subtitle file as separate deliverables.

## A three-word check

For a fictional clip, approve **“We ship Friday”** as one cue from 00:02 to 00:04. Keep the three internal word timing marks. Export with the intended phrase-caption mode, then play the actual delivery file with selectable caption tracks turned off. The full phrase should stay visible across those internal word boundaries rather than flashing “We,” then “ship,” then “Friday.” Check just before and after the cue as well.

- **Confirm the exact edit.** Check the same video revision, language and audio track the viewer will receive. Look at phrase boundaries and cuts, and verify readability and fit at the delivery size.
- **Keep word timing as separate data.** An optional word-following mode should be an explicit choice. Showing each word alone is not necessarily the intended karaoke effect. If that style is unsupported, report the limitation rather than silently switching modes.
- **Check the sidecar on its own.** Verify its cue text and timing in the delivery player. Turning off selectable captions during the first test does not mean deleting them. Preserve an approved accessible track and relevant non-speech information. [W3C captions guidance](https://www.w3.org/WAI/media/av/captions/).
- **Fix the presentation first.** If the words and timings are right but the video blinks one word at a time, inspect the rendering mode before re-transcribing or scrapping the timings.

[Conveyor issue #2476](https://github.com/nonagenticai/conveyor/issues/2476) documents the difference between phrase-level sidecar output and per-word burn-in in one project. This example is a static checklist, not a reproduced renderer test. For authorized YouTube material, the [TubeText YouTube Fast schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents optional SRT output for use as draft cue input. It is not a video renderer, karaoke formatter or substitute for checking the final export.
