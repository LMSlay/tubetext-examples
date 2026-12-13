# Verify the exact YouTube caption locale before retrying

A request for Latin American Spanish can fail before a provider checks the video. It can also be accepted and return a different Spanish track. Those are different problems and neither is fixed by relabeling the result.

[YouTube's caption resource](https://developers.google.com/youtube/data/reference/rest/v3/captions) uses BCP 47 language tags. [BCP 47](https://www.rfc-editor.org/rfc/rfc5646.html#section-2.1) allows three-digit region subtags; [IANA](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) assigns `419` to Latin America and the Caribbean. So `es-419` is a valid tag, but that does not prove a particular video offers such a track.

| Observation on a fictional video | What to record |
| --- | --- |
| The form rejects `es-419` before contacting the provider | Input validation failed. Track availability is still unknown. |
| The authorized track list shows only `es-ES` | The exact track was not observed in this list. |
| The response returns `es` | Generic Spanish was returned. Accept only if that fallback was approved. |
| The response returns `es-419`, but it was newly translated | The tag matches, but this is not the original authored track. |

Before retrying, record the exact video edition, requested tag, whether the requirement is strict, actual returned locale and source type. Check a sample of the delivered text. If you cannot inspect the track list or the response does not identify its language, call it unknown rather than guessing. Don't pay to re-transcribe simply because a valid tag was rejected by an input validator.

[Media-recs issue #30](https://github.com/Fooftilly/media-recs/issues/30) describes a validator that rejects a numeric region before it reaches the caption provider. That is a source-code example, not a test of live track availability.

[TubeText YouTube Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents an ordered language preference and fallback behavior. A preference is not an exact-match guarantee. Check the [returned language and source](https://apify.com/tubetext/youtube-transcript-fast/output-schema) before approving a result; a generic captions source label alone does not prove human authorship. Use only authorized sources. This is a static example, not a live provider test.
