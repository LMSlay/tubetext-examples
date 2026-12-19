# Verify the returned caption language and provenance

A batch requesting Spanish subtitles may produce three superficially similar SRT files: a publisher-supplied Spanish track, a machine-translated Spanish track, and an English fallback saved under a Spanish filename. Treat them differently before handing the batch to a localization reviewer.

**Keep the request and the receipt separate.** Record video ID, requested language and allowed fallback order. In the receipt, store the actual language, source type when verified, and cue coverage. Keep requested language out of the filename until you verify what was returned. If source type is not exposed or cannot be verified, use `unknown`; a language code does not establish publisher approval.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents `languages`, `preferManualCaptions` and optional `aiFallback`. A preference is not proof of which track was delivered. For a workflow that needs publisher review, don't silently substitute generated speech recognition, platform translation or another language. [TED's process](https://www.ted.com/participate/translate/get-started) provides a concrete example of separate approval of original and translated tracks; it is not a policy shared by every uploader.

**Keep track discovery and download separate.** If a target track is listed but its request returns 429, record `listed_not_retrieved` with the observed error. If one track succeeds, that doesn't establish that every target track is reachable. If a payload is nonempty, check plausible text and cue coverage at the start, middle and end; don't assume that an export with one cue is a complete target track. Review language identity against actual content with context, not a single shared word or a name.

| Static input | Archive decision |
| --- | --- |
| Spanish requested; verified publisher Spanish and full cue coverage | Publisher target verified |
| Spanish requested; full Spanish track verified as machine translation | Machine target, not publisher reviewed |
| Spanish listed, download 429; English source retrieved | Spanish retrieval unresolved; English fallback separate |
| Spanish filename, English text | Reject as Spanish; correct the receipt |
| Target output has cues only in the opening | Partial until the remainder is checked |

These are static acceptance cases, not an Actor run, a download workaround, or a promise that a particular track is available.
