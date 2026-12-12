# Verify audio and subtitle tracks after video conversion

“No re-encoding” describes what happens to streams that are copied. It does not tell you which audio or subtitle tracks were included. An export can play normally and still omit the alternate language, audio description, or approved captions. [FFmpeg's stream selection documentation](https://ffmpeg.org/ffmpeg.html#Stream-selection) separates these two operations. [eyecansee issue #442](https://github.com/IoSonoPiero/eyecansee/issues/442) is a reported example, not a test of every converter.

## Make a short list of what must arrive

List the intended source version and required tracks by language **and** role, not by track number. For example, English main audio, Spanish dub and English audio description are three distinct requirements. Full captions, forced translations and commentary are not interchangeable. Note which subtitles must be selectable in the video and which can be delivered as a separate file. Keep the master and approved subtitle sources unchanged.

| What you observe in the output | What to verify |
| --- | --- |
| Two audio streams are present, as expected | Select and listen to both. One might be the commentary instead of the required dub. |
| The stream number changed, but the language and role match | Check the actual audio and default track selection before calling it a loss. |
| A caption exists only as a sidecar | Confirm that format is allowed and the delivery player loads the exact matching file. |
| A stream is listed but not selectable | Check the intended player and delivery format. Presence in a file inventory alone does not pass. |

## Inspect the actual delivery, not the preview

1. Compare the input and output inventories. A local inspector such as [ffprobe](https://ffmpeg.org/ffprobe.html#Main-options) can list embedded streams and metadata; it can't tell you whether a mislabeled track actually contains the correct voice or captions.
2. Open the actual export with the player or platform you are delivering to. Select each required track, listen around a recognizable line, and check an early and late subtitle cue. Confirm default and forced behavior where required. If a language or role is missing from the label, don't guess: compare against the approved reference.
3. Recover a missing track from the original or from an approved matching sidecar before creating any new transcript. If the destination cannot carry a required stream, agree on an alternative that preserves its purpose and test that alternative. Don't silently substitute burned-in text for a selectable caption track.

If a supported, authorized recording really has no usable text, [TubeText's audio and video transcript Actor](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) lists draft transcript and subtitle outputs. Provide the intended authorized audio, not an ambiguous file with multiple mixes, and review any draft before delivery. TubeText does not repair an omitted track or package the video. The examples above are fictional; no live conversion or Actor run is claimed.
