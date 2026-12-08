# Separate transcript cache hits from fresh-video coverage

A fast response for a popular video can prove that a provider returned that transcript, with that language and those timings. It does not prove the provider can retrieve newly published captions, recognize an absent track, or respond as quickly when its stored copy is unavailable.

A [public transcript integration design](https://github.com/lirtual/mcp-workers/issues/1201) shows why this matters: its initial samples established that text and pagination worked on the observed cache-hit path, not that the other paths worked. That is a useful first check, with a limited conclusion.

## Keep these observations separate

| Existing observation | What it supports | What it does not establish |
| --- | --- | --- |
| Two successful responses explicitly marked as provider cache hits | Two observed stored-result responses | Fresh extraction success or typical fresh latency |
| Successful response and no provider cache field | One observed response, cache state unknown | A verified cache miss |
| HTTP response with an `Age` header | Evidence about the HTTP response's age | Whether the backend just acquired the subtitles |
| Explicit provider error for the chosen language | One observed failure in that request context | No captions in every language |

[HTTP caching](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.1) describes the age of the response carried over HTTP. It is not a freshness clock for the subtitle source. A first request **from you** can still be cached by the provider. Do not force cache misses or change request options just to claim a broader test.

## Report a small comparison honestly

Record the source video ID, exact requested and returned language, timestamp coverage, pagination status, provider-reported cache state, request outcome, and any charge you can actually verify. Compare like-for-like groups. For example, with two known hits and one unknown cached state, report **2 hits, 1 unknown, 0 confirmed misses**, not “3 fresh tests.” Keep disabled AI fallback versus generated text explicit if that matters to the job.

For [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast), apply this checklist to the evidence your exports actually provide. If something is not in the response or your records, keep it unknown. These rows are illustrative, not a live run or a claim about a specific provider's freshness, price, or cache internals.
