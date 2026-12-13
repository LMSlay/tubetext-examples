# Distinguish a rate-limited subtitle search from no match

“No qualifying subtitle” means a search ran and the candidates didn't meet your requirements. It does not mean that the search was skipped, throttled, or interrupted. Treating these as the same can send a whole library into unnecessary manual review or paid transcription.

In [HolyArrs issue #2101](https://github.com/HolyArrs/HolyArrs/issues/2101), the reporter described a 67-title batch in which 40 titles were marked as lacking a suitable result despite no source being queried for those titles. That's one reported batch. The [pinned release search path](https://github.com/HolyArrs/HolyArrs/blob/c470fc5cb887e82e4930b016395800694e486202/app/backend/internal/subtitles/search.go#L176-L214) shows that a source error can skip its results. This is not evidence that all empty results across tools are throttling.

## Record coverage before grading results

| What happened | What the result should say |
| --- | --- |
| No eligible source configured | Not searched. Explain which source or language coverage is missing. |
| A source throttled, timed out, or was skipped | Deferred if nothing completed; partial if other eligible sources answered. A completed search on one source doesn't stand in for another. |
| Required sources answered completely, no candidate met the criteria | No qualifying match in the sources checked, for this release, language and criteria. |
| Suitable result located, download blocked or quota exhausted | Match found, download pending or unavailable. Don't label it as a missing match. |
| Subtitle delivered | Verify the actual file matches the intended edition, language and timing before accepting it. |

Define your required source set, title identity, release or edition, language and matching criteria before the batch. Distinguish a complete empty result from a response that simply stopped after one page. Keep per-source states and the next eligible retry time. Don't let repeated deferrals consume the same counter as completed searches. Where the provider sends HTTP 429, [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585#section-4) describes rate limiting and the optional Retry-After header. Follow the provider's documented limits and wait guidance; don't rotate accounts or routes to work around them.

## Test with a fictional four-title batch

Use a mock catalog with no actual media or provider calls:

1. **Title A:** all required sources return a complete candidate list, but none fit the target edition. Report no qualifying match.
2. **Title B:** the first source rate-limits before any search and no other source runs. Report deferred, not absent.
3. **Title C:** one source answers and another does not. Record partial coverage and resume only the outstanding work when eligible.
4. **Title D:** one candidate matches but cannot be downloaded within quota. Save the authorized match reference, and report delivery pending without starting transcription.

When resuming, check the same edition and language and keep already-accepted assets intact. If an editor changes the required cut or language, don't reuse an old no-match decision silently. In a summary, put completed no-match, deferred/partial, and matched-but-undelivered in separate buckets. An unresolved search is not an instruction to run paid speech recognition. Escalate separately when a truly missing track and permission justify that choice.

This is a synthetic acceptance checklist, not a runtime test of HolyArrs or any caption provider, and it does not prescribe a universal timeout, quota or retry interval.
