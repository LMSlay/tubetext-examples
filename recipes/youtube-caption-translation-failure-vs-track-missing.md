# Keep the original YouTube caption result when translation fails

For a video you are authorized to manage, the [YouTube captions resource](https://developers.google.com/youtube/data/reference/rest/v3/captions) describes the source track. In [captions.download](https://developers.google.com/youtube/data/reference/rest/v3/captions/download), `tlang` requests a machine translation of that track. Selecting an existing Spanish caption and translating a Japanese caption into Spanish are different operations.

| Fictional observation | Record it as |
| --- | --- |
| Japanese source track downloaded; requested Spanish translation failed with a temporary error | Source present. Spanish translation unavailable for this attempt. |
| Track list loaded; no Spanish track listed | No listed Spanish source track; a translation may still be possible. |
| Track list request failed before returning anything | Track inventory unknown. |

Store the source track ID and language separately from target language, translation status and last error. Keep a successful source payload intact. A retry should target the failed step, respect the provider's retry guidance, and not overwrite the source with a partial response. Leave the Spanish output pending rather than publishing Japanese under a Spanish label. If you cannot access the track inventory, do not silently turn the error into “no captions.”

The [TubeText YouTube Transcript Actor](https://apify.com/tubetext/youtube-transcript-fast/input-schema) takes an ordered caption-language preference and can return the original auto-generated transcript if the preferred track is unavailable. That's a source fallback, not a translation. Check returned language before routing it to a language-specific output. The table's status labels are examples for your own workflow, not claims about Actor fields. Check [pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) before retrying metered jobs. TubeText Labs maintains the Actor. Fictional fixture only; no API or Actor run.
