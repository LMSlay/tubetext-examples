# Check podcast enclosure size separately from audio duration

A podcast item's `enclosure.length` is a byte count, not the number of seconds to transcribe. The [RSS 2.0 enclosure specification](https://www.rssboard.org/rss-specification#ltenclosuregtSubelementOfLtitemgt) defines URL, length in bytes and MIME type. [Apple's feed requirements](https://podcasters.apple.com/support/823-podcast-requirements) also call for unique enclosure URLs and support for HEAD and byte-range requests.

| Illustrative enclosure | What it says |
| --- | --- |
| 19,200,000 bytes, plays for 20:00 | File size is 19.2 MB; speech processing is based on the media's duration, subject to the tool's rules. |
| 19,200,000 bytes, plays for 40:00 | Same file size, twice the playback duration. Bitrate can differ. |
| Range response says `Content-Length: 1` and `Content-Range: bytes 0-0/19200000` | If this is a successful HTTP 206 response to a one-byte request, the 1 is the response body's size, not the full audio file's size. |

1. Start with the exact RSS item and its enclosure, not the feed URL or a page with the same title. For audio you own or have permission to process, check the media response and redirects. Keep private feed and signed URLs out of shared notes.
2. Check duration independently with the source player or a local media inspector. A response can claim an audio MIME type without proving the whole episode plays, and a feed's declared duration can be stale. Keep the observed version and date.
3. Estimate processing from duration, output choices and current event pricing. Reuse a matching public or publisher-provided transcript before ordering a new one. A byte count can help estimate transfer size, but it cannot distinguish an edited cut from a differently encoded copy.

[TubeText's Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript) documents podcast RSS and Apple Podcasts inputs with transcript and optional timed files. Its [pricing](https://apify.com/tubetext/podcast-transcript/pricing) is usage based; check applicable processing, transcript, optional speaker and start events. It is not an RSS enclosure validator. TubeText Labs maintains the Actor. The numbers and headers are synthetic; no podcast, request or Actor run was tested.
