# Rename a transcript speaker without rerunning transcription

If the right person is already attached to the right lines, changing their display name should not move any timestamps, alter the words, or regenerate the transcript. Keep a recording-local speaker ID on each segment and store the display name separately. A name in an exported subtitle is not a durable database key.

## A fictional, three-segment check

| Segment | Span | Speaker ID | Original display |
| --- | --- | --- | --- |
| s1 | 00:02–00:04 | p01 | Speaker 1 |
| s2 | 00:05–00:08 | p02 | Speaker 2 |
| s3 | 00:09–00:12 | p01 | Speaker 1 |

The editor confirms `p01` is Alex. Change only the display map `p01 → Alex`. The next export must label **s1 and s3** as Alex, leave **s2** as Speaker 2, and preserve all three time spans and utterances. Apply the same edit twice: the second application should create no new segments and make no further content change. Render the transcript and subtitle from the same updated map; a previously downloaded file doesn't update itself.

- **Rename is not reassign.** If s3 actually belongs to p02, fix s3's speaker ID separately and spot-check the audio. Do not rename p01 to hide an attribution error.
- **IDs are recording-local unless you verified a cross-recording match.** Two episodes with “Speaker 1” need not have the same person.
- In [WebVTT](https://www.w3.org/TR/webvtt1/#webvtt-cue-voice-span), a voice annotation represents a name, not an application ID. Keep the stable mapping alongside the export. Where names must be readable in the player, [check voice labels versus visible text](webvtt-voice-span-vs-visible-speaker.md).

For authorized public podcast episodes, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) documents estimated beta speaker labels and separate optional SRT, VTT, and segment outputs. That does not establish durable speaker IDs or a rename API. Verify the labels before assigning names and keep the mapping in your own editing workflow. TubeText Labs maintains the Actor. This is a static fictional example; no audio or Actor run was used.
