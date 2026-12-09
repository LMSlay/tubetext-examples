# Pick one timed transcript when a podcast RSS item lists multiple formats

A podcast RSS item can point to a reading transcript, captions and translations. If you import every link as a new transcript, an episode can appear twice in search or show the same cue twice during playback.

[The Podcasting 2.0 transcript tag](https://podcasting2.org/docs/podcast-namespace/tags/transcript) permits multiple tags per item. Each declares a media type. An omitted transcript language inherits the feed's RSS language; it does not establish the spoken language independently. A `rel="captions"` tag identifies a caption resource, but verify the times in the file before enabling seek.

## Example: a French feed with three resources

| Resource on the same episode | For a French player with seek |
| --- | --- |
| `text/html`, no language | Keep as a reading link; it does not have verified cues in this example. |
| `text/vtt`, no language, `rel="captions"` | Prefer if the player parses WebVTT and the cues match this edition. |
| `application/x-subrip`, `language="en"`, `rel="captions"` | Offer as English; do not silently substitute it for French. |

If the item also lists a French SRT, keep it as an alternate rendition. Choose the first **usable** file for the requested language and capability according to an explicit app preference, not RSS tag order. For example, prefer VTT for your VTT player, then try a same-language SRT only if your app can parse or convert it. The namespace does not require this priority.

If two French files disagree, preserve both source URLs and check opening speech and several later cues against the episode's exact audio. They can be editions, not interchangeable encodings. Do not concatenate files or count both as independent transcript coverage. If only reading text works, label it as such and leave seek disabled rather than inventing timing.

See the [format details](https://podcasting2.org/docs/podcast-namespace/examples/transcripts/transcripts) and [how to validate the downloaded file](podcast-transcript-file-type-vs-mime.md). When no suitable publisher file exists, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is a separate fallback for eligible public audio you may process. Generated text is not a publisher caption file.

Fictional example, 2026-12-09. No live feed, player, or paid Actor run tested.
