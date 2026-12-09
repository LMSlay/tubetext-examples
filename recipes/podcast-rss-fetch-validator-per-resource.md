# A podcast feed returned 304. Does that mean its transcript is unchanged?

A conditional request for the feed only checks the feed response. The audio and transcript resources can change at the same URLs without any change to the RSS XML. If your archive depends on those files, track freshness for the URLs separately.

| Fictional check | Response | What the archive can conclude |
| --- | --- | --- |
| Feed URL sent with its saved ETag | `304 Not Modified` | Reuse the cached feed representation. |
| Episode audio URL sent with its own saved ETag | `304 Not Modified` | Reuse the cached audio representation. |
| VTT URL sent with its own saved ETag | `200 OK`, new tag | Refresh the transcript after checking the response parses as VTT and fits the same audio. |

[HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.4.5) defines 304 for the selected representation of a conditional request. Do not send the feed's ETag to the audio or transcript URL, even if they came from the same RSS item. Keep validators with the fetched resource and relevant request variant, such as a representation selected by request headers. A 304 does not contain fresh document bytes, and an unchanged episode GUID identifies the episode rather than the current bytes at every linked URL.

1. Save each selected resource URL, last successful response, and available validator. When a new URL appears, treat it as a new resource and verify it.
2. On the archive's normal review schedule, revalidate the specific editor-approved media or transcript that matters. If the server offers no validator, use the normal permitted fetch policy and compare content when you have both copies. If you only checked the feed, label the linked asset status **not checked**.
3. If the audio revision changed, recheck cue alignment even if the linked transcript is unchanged. If only the transcript changed, validate the new file before generating replacement text.

The [Podcasting 2.0 transcript tag](https://podcasting2.org/docs/podcast-namespace/tags/transcript) points to a linked file. See [how to check what the transcript URL serves](podcast-transcript-file-type-vs-mime.md) for file-level validation. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is a separate fallback for supported public audio you are allowed to process, not a feed freshness check. Fictional responses only; no live feeds or paid runs.
