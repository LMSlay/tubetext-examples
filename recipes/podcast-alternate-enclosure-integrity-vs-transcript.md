# A podcast enclosure checksum verifies bytes, not the transcript

A podcast feed can publish several versions of an episode. Before comparing transcripts, record exactly which media file you processed. Even when a checksum matches, it cannot tell you whether the captions are complete, use the intended language, or match the audio.

[Podcasting 2.0's integrity element](https://podcasting2.org/docs/podcast-namespace/tags/integrity) is optional inside a `podcast:alternateEnclosure`. It can carry an SRI digest or a PGP signature for the associated media. The [alternate enclosure specification](https://podcasting2.org/docs/podcast-namespace/tags/alternate-enclosure) allows companion versions and alternate sources. Do not reuse an alternate enclosure's checksum for the main RSS enclosure, a different encode, or a transcript file.

## Fictional integrity check

| Observation | Record |
| --- | --- |
| The downloaded MP3 matches the expected hash for the chosen alternate enclosure | Media bytes matched the declared digest; transcript remains unverified |
| A different rendition has a different hash | Record each selected rendition separately; this comparison alone is not a failure |
| The downloaded copy of the chosen rendition doesn't match its declared hash | Flag the mismatch; verify the publisher's current feed, the actual response and the selected rendition before reusing that file |
| The chosen source has no applicable integrity value | Integrity not checked against a publisher claim, not a mismatch |

A matching digest only compares bytes to the expected value you received. It does not independently authenticate the feed or grant permission to reuse audio. For episode transcripts, keep the show ID, episode GUID, chosen rendition, and transcript language separate; spot-check timed passages against the verified media.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) documents RSS and Apple Podcasts inputs. This checksum check is separate preflight, not a documented Actor feature. All cases are illustrative: no episode, signature or Actor was tested.
