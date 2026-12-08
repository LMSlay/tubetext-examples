# A podcast live stream ending does not publish the replay

If your podcast feed announces a live show, don't put it in a finished-episode transcription queue just because its scheduled end has passed. A live entry and a replay are different things, even if they share a title.

The [Podcasting 2.0 Live Item specification](https://podcasting2.org/docs/podcast-namespace/tags/live-item) defines the channel-level `podcast:liveItem` and its `pending`, `live`, and `ended` states. Planned start and end times are approximate; read the status the feed actually reports. The live entry can include an enclosure or [fallback page](https://podcasting2.org/docs/podcast-namespace/tags/content-link), neither of which guarantees a finished downloadable episode.

| Synthetic feed snapshot | What to do for a finished-episode export |
|---|---|
| `liveItem status="pending"`, planned start already passed | Keep it pending; don't infer the stream has started. |
| `liveItem status="live"` with a stream link | Track it separately; don't pass it as a completed episode. |
| `liveItem status="ended"`, no replay `item` | Record “no replay found in this feed.” Don't call it missing speech or a failed transcript. |
| Ended live entry plus a separate `item` with a replay enclosure | Check that the file belongs to the intended episode before adding it to the export queue. |

Read the element by namespace URI, not the author's chosen XML prefix. Keep the live GUID and replay GUID as separate source identifiers. Match the replay using positive evidence from the publisher, not the title alone. An enclosure is a candidate, not proof the media is incomplete or complete: verify the type, access, and version before spending on transcription.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is an option for eligible published feed episodes. This example checks four fictional XML snapshots only; it does not test a stream, run the Actor, or claim live transcription support.
