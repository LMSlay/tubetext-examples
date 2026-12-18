# Tell a video fetch timeout from a batch callback failure

A batch can return only the transcripts that succeeded. If the first video's request timed out, a one-row output may actually belong to the second video. If your own callback threw while saving a result, that's a different failure from a timeout while fetching captions. Treating both as “try the provider again” can hide a local bug and repeat work.

- **Record the attempted video ID before fetching.** Keep its outcome separate from the output array. A missing row without attempt evidence is `not attempted or unknown`, not `no captions`. Use the observed ID, not the list position, when matching or resuming.
- **Scope continue-on-error to expected provider errors.** Catch the transport/parser failure around the fetch, retain video ID and cause, and attempt the next item only when the caller selected that policy. Leave consumer callbacks or persistence outside that catch; otherwise a local error can be misclassified as “no transcript.” See [Ruby's exception handling](https://ruby-doc.org/3.4/syntax/exceptions_rdoc.html) for how the rescue scope and exception class determine what is caught.
- **Validate and publish per item.** A fetched transcript that couldn't be written is not a completed export. Stop or surface the local error, keep earlier outputs, and note later IDs that weren't started. Only retry IDs with a known retryable cause and approval; first try to recover any result already fetched.

| Synthetic three-video test | A | B | C |
| --- | --- | --- | --- |
| Continue on request failure, A times out | Fetch failed | Export saved | Export saved |
| Fail fast, A times out | Fetch failed | Not attempted | Not attempted |
| A saved; B fetched but callback for B throws | Export saved | Local callback failed | Not attempted |

The cases above assume a sequential loop. Concurrent batches must distinguish already-started work from not-attempted work before resuming. For an existing successful batch record, use [the video-ID backfill guide](youtube-caption-backfill-by-video-id.md) to verify which results are missing. [youtube-transcript-rb #11](https://github.com/stadia/youtube-transcript-rb/issues/11) is a closed regression example, not an outstanding integration request. [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript) is an optional source for supported authorized inputs; this guide describes the caller's bookkeeping, not TubeText's retry or failure behavior. No provider, Actor, or reported library was run.
