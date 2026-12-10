# Check whether your HLS transcript includes audio description

Two HLS audio renditions can both be marked English, but only one may contain a narrator describing the action. If a quote appears in your transcript but not in the dialogue, check the selected audio rendition before treating the extra line as a transcription error.

For streams authored to [Apple's HLS specification](https://developer.apple.com/streaming/hls-authoring-specification-for-apple-devices.html), Descriptive Video Service (audio description) is marked with `CHARACTERISTICS="public.accessibility.describes-video"`. The specification also requires it to be auto-selectable and recommends that its name indicate the descriptive service. Language and channel count alone do not identify which version you have.

- In the master playlist, identify the audio group used by the video variant, then record the selected `TYPE=AUDIO` rendition name, language and characteristics. Don't infer the role from an audio filename alone.
- Listen at the unexpected line in both already-accessible renditions. Keep the role with the excerpt, so words spoken by an audio describer aren't attributed to an on-screen speaker. If metadata is missing or conflicts with playback, leave the role unknown until you can verify it.
- For a dialogue-only quote search, use the appropriate original rendition. For a transcript meant to convey what happens on screen, keep useful audio-description content and label it, rather than silently removing it. See [W3C's guide to descriptive transcripts](https://www.w3.org/WAI/media/av/transcripts/).

Synthetic example: at 00:22, both tracks contain “Let's try it again.” Only the descriptive track includes “She slides the blue card across the table” just before it. The latter may be correct transcription of the chosen track, but it isn't dialogue from the scene. These are illustrative checks, not a capture from a live stream.
