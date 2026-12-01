# Match a podcast transcript to the main or alternate RSS enclosure

An RSS episode can have one main media file and one or more alternatives. Before generating or reusing a transcript, identify the file your listeners will actually play. An episode title or GUID identifies the episode, not the exact media version or playback clock.

- **Main media:** RSS `<enclosure>` supplies the main file URL, byte length and media type. [Apple's feed requirements](https://podcasters.apple.com/support/823-podcast-requirements) require this tag for each episode.
- **Alternate media:** [Podcasting 2.0's `<podcast:alternateEnclosure>`](https://podcasting2.org/docs/podcast-namespace/tags/alternate-enclosure) can point at a different encode, an audio-only counterpart or companion media. The file location is in a nested [`<podcast:source uri="…">`](https://podcasting2.org/docs/podcast-namespace/tags/source). Don't assume all apps pick this source.
- **Existing text:** A `<podcast:transcript>` is a separate text track. Check the language and cue timings rather than treating the presence of a transcript link as proof that it fits each media variant.

## Worked example

Synthetic episode: the main MP3 is 31 minutes. The alternate video is 33 minutes and includes a visual introduction. The same guest starts at **04:10 in the MP3** and **06:10 in the video**. The feed's VTT puts the first guest line at 04:10. It matches that spot in the MP3 but not the video. Check a later identifiable line too: later cuts can make a single offset wrong.

For each output, keep `episode_guid`, `selected_media_url`, `media_duration` and the identified cue together. If the alternate is merely a different encode of the same cut, test several cues before buying another transcription. If the transcript doesn't match and you have permission to process the exact file, [TubeText's Podcast & Video Transcript input](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) accepts a supported direct public media URL and offers SRT and VTT output. Providing the selected URL removes ambiguity about which RSS tag gets resolved; it doesn't guarantee two players receive identical dynamic audio.

No real media or Actor run is used in this example. For dynamically inserted ads and later cuts, see the [audio-version timestamp check](podcast-transcript-audio-version-timestamps.md).
