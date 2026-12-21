# Choose a podcast RSS transcript track for a timed quote

The first transcript listed in a feed can be the right language but have no usable timestamps. Choose a track for the specific episode, language and recording you're citing.

### A static example

Say the episode item has these three tracks and the feed language is English:

| Order | File type | Declared language | Caption declaration | Use for an English timed quote? |
| --- | --- | --- | --- | --- |
| 1 | `text/plain` | English | None | Search for wording; this example has no cue times. |
| 2 | `application/x-subrip` | Spanish | Captions | No; wrong language for this quote. |
| 3 | `text/vtt` | Omitted | None | Check this first; it inherits the feed language and can contain valid cues. |

[Podcasting 2.0's transcript specification](https://podcasting2.org/docs/podcast-namespace/tags/transcript) allows multiple tags per episode, with a URL and MIME type on each. The language inherits from the feed when omitted; if neither declares a language, keep it unknown pending inspection. The optional caption declaration is a hint, not proof the file downloaded, parses or matches your audio.

### Before saving the citation

1. Read the tags under the specific episode's RSS item. Keep the feed and episode identifier, transcript URL, declared or inherited language, file type and actual recording used.
2. Open the candidate file and check that the phrase has valid cue start and end times. A correct language label alone doesn't validate the text or the timing.
3. Seek to a spoken phrase near the planned quote. If the episode has an ad break, check spoken anchors on both sides. Same episode title does not prove same audio cut. Don't apply one global offset when the anchors disagree.
4. If only an untimed track works, save it as text-only or locate and verify the quote manually in the recording. If no matching publisher track is usable and you're authorized to process the recording, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) offers speech-derived timestamps and optional subtitle output. Treat this as a separately labeled draft, check the exact source and costs, and verify playback before quoting. This does not publish to RSS or replace the publisher's captions.

The table is synthetic, not an Actor run or a claim about which track a particular app will display.
