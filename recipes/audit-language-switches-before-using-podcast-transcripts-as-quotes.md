# Audit language switches before quoting a podcast transcript

A multilingual episode can contain a fluent machine-generated translation where the editor expected the speaker's original words. A transcript language field is not a guarantee about every sentence.

A [public faster-whisper issue](https://github.com/SYSTRAN/faster-whisper/issues/1476) reports that one German–English–German test recording yielded German output for an English passage even though language detection identified English. A later comment reported a similar Hindi–English case. That is a reported behavior in another implementation, not a reproduced defect in TubeText or a guarantee about any model configuration.

## Start with an existing export

The [TubeText Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript) accepts RSS, Apple Podcasts and direct audio links. Its [input schema](https://apify.com/tubetext/podcast-transcript/input-schema) documents optional `includeSegments` (default false) for start, duration and text in seconds; the [output schema](https://apify.com/tubetext/podcast-transcript/output-schema) contains a row-level `language`. Neither documents a language confidence, source-language label or translation flag for each segment. A timestamp points to a place to review; it does not authenticate wording.

Use audio you are authorized to review, preferably the exact recording represented by the stored export. Listen before and after the proposed quote, especially where guests change language. A reviewer who understands both languages should record the actual spoken language(s), whether the words agree, and any unresolved ambiguity. Save the raw export alongside reviewed text, the source identity and the time range. Do not rewrite the raw segment to make it look original.

## Static example

These six invented windows are not transcripts of real recordings or results of running an Actor. Every window is assessed using independently reviewed audio, not automatic language inference from spelling. The row's language is hypothetically `de` throughout.

| Seconds | Exported words | Independent review | Quote disposition |
| --- | --- | --- | --- |
| 10–13 | Guten Morgen. | Speaker said the same German words | Original, reviewed |
| 90–94 | Wir beginnen jetzt. | Speaker said “We start now.” in English | Translation mismatch; not verbatim |
| 94–97 | We start now. | Speaker said the same English words | Original, reviewed |
| 110–115 | Wir use this method. | Reviewer hears those exact mixed-language words | Original, reviewed; mixed |
| 140–143 | Guten Morgen. | Speaker said different German words | Wording mismatch; not verbatim |
| 150–154 | We agree. | No independent listening yet | Unreviewed |

Here, three windows are eligible for original-language quoting after review, two require correction or explicit translation labeling, and one remains unreviewed. The episode-level language label does not change those outcomes.

For a local review table, keep the original segment unchanged and add your own `sourceLanguageReviewed`, `exportLanguageReviewed`, `wordingMatches`, `quoteState` and `reviewEvidence` fields. These are downstream review fields, not documented Actor output. If a quote crosses two segments, review the entire range as well; don't assume that two separate successful reviews certify an unseen boundary.

## Verification and cost

- Same language is not the same as exact wording; check numbers, negation, names and omitted phrases.
- A correct translation may be useful as a translation, never as a direct quotation in the original language. Use a separate translation field or appropriately labeled quotation.
- A language switch could be legitimate within a sentence; preserve it rather than applying automatic language normalization.
- Missing review evidence is unknown, not verified or rejected. If the exact audio is inaccessible or a timing boundary is ambiguous, withhold the original quote.
- Review existing exports first; a new transcription can be chargeable and may not fix the mismatch. Consult [current pricing](https://apify.com/tubetext/podcast-transcript/pricing) before authorizing a new run.

This is a manual quality-control pattern for downstream podcast research. It is not an Actor feature, an automatic translation detector, a benchmark, or a report of live API testing.
