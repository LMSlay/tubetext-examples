# Check the delivered read-aloud audio even when the transcript matches

A transcript can contain the expected word even when the learner hears the wrong pronunciation. A language hint can help a recognizer choose a plausible spelling; it does not verify the spoken sound.

1. **Open the same audio the learner hears.** Record the lesson, item or option ID, published version, intended word and language, and the audio asset used by the final player. A preview or a retake does not verify an older version still being served.
2. **Give a reviewer the intended meaning and context.** Use someone proficient in the target language and familiar with expected pronunciations for the lesson. Ask them to listen to the exact clip, plus nearby prompt or sentence context when available. Distinguish a clear wrong word or language from a legitimate regional pronunciation, homophone, code-switch, or very short ambiguous sound. If they cannot tell, mark it for review. Do not infer a speaker’s background from accent.
3. **Use text and language tags as triage.** The expected script, configured voice locale, and a matching transcript help narrow the search. An unhinted detector can flag a mismatch, but short clips may supply too little evidence to classify reliably. Neither a match nor a mismatch alone warrants replacing audio.
4. **Replace only confirmed bad clips.** Keep known-good clips and their mapping. Label the retake with its own version, check the correct lesson option still triggers it, and listen again from the release player. If the correct pronunciation is clear only in context, document that context with the review.

| Observation | Release decision |
| --- | --- |
| Transcript matches, competent listener hears the wrong word | Hold that audio asset and check its mapping or retake it |
| Detector disagrees, listener confirms an accepted variant | Do not reject it on the detector result |
| Isolated clip is too short or ambiguous | Review it with the lesson context before deciding |
| Retake passes, but the player still serves the prior clip | Release remains unverified |

[WorksheetPlay issue #264](https://github.com/hershalpandya/WorksheetPlay/issues/264) describes a parent hearing a classroom read-aloud option differently from its transcription check. The [project’s versioned lesson notes](https://github.com/hershalpandya/WorksheetPlay/blob/c37c1e67ec78a4bcdd4de503c7746f6e74277552/docs/conjugation-games.md#lessons-learnt) describe related pronunciation review concerns. This is an editorial QA checklist; it neither establishes the cause of that report nor claims a TubeText tool can validate pronunciation.
