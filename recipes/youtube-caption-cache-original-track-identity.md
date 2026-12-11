# Keep the original YouTube caption track on a cache hit

If a first request returns the original-language captions and the same request later returns captions for a dub, compare the two selected tracks before debugging speech recognition. A video ID identifies the video, not a unique language, audio variant, or caption track.

## Preserve what was requested and what was returned

- Record the video ID, requested language, whether dubbed audio or translated captions are allowed, and the requested audio variant where the source exposes one. For reusable cache keys, preserve these choices plus the provider contract or version that produced the result.
- Record the actual caption track identifier (if available), returned language, track kind, audio association and whether caption text was translated. YouTube's [caption resource](https://developers.google.com/youtube/data/reference/rest/v3/captions) documents separate fields for language, track kind and associated audio type. An automatic caption can be in the original language; an “original” label by itself is not a complete provenance record across different interfaces.
- Run the same request once against an empty test cache and once against a populated one. Compare **actual selected track evidence**, not just a matching cache key or a nonempty transcript. For legacy cached rows without the evidence needed for a strict original-only request, mark the result unverified or treat the row as a miss. Don't silently relax the request or trigger paid fallback.

| Synthetic result for an English original-only request | Reuse? |
| --- | --- |
| English captions with verified original audio association | Yes, if the video and revision scope also match |
| Spanish captions associated with a Spanish dub | No |
| English text with unknown audio association | Not for this strict request |
| English text translated from another variant | No |

Keep the raw cached row for diagnosis. Compare [dubbed audio and caption language](youtube-auto-dub-caption-language.md) before deciding whether the unexpected track can satisfy a separate, explicitly requested translation.

The examples are synthetic. They don't claim that a particular provider exposes all these fields or that a new transcription is required.
