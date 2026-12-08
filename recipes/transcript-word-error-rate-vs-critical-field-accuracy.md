# Check critical fields separately from transcript word error rate

A transcript can get almost every word right and still get the one field you need wrong. Before picking a speech-to-text provider for a workflow that reads quantities or dates, score those fields separately from the transcript as a whole.

## A small example

Reference (20 words): “please send the revised invoice to our office tomorrow morning and confirm that the total comes to forty dollars today”

If the only substitution is `forty` → `fourteen`, word error rate is 1/20 (5%). A workflow that needs the invoice total still has zero correct totals out of one. If the only substitution is `revised` → `updated`, word error rate is also 5%, but the amount and currency are both right. These are fictional inputs, not provider results.

## Make a reusable scorecard

1. Label the exact same audio for each provider. Record the reference transcript, audio version, language, and a typed reference for each required field, e.g., amount `40`, currency `USD` **only if** the recording or a predeclared task context actually identifies USD. “Dollars” alone need not be US dollars.
2. Compute word error rate as substitutions + deletions + insertions, divided by reference word count. Use a fixed tokenizer, normalization policy and aligner; for an aggregate, sum error counts and reference words before dividing. [NIST SCTK alignment documentation](https://github.com/usnistgov/SCTK/blob/master/doc/sclite.htm)
3. Choose normalization in advance: `forty` and `40` can represent the same amount; `fourteen`, an absent amount, or a wrong currency cannot. Score against the required field, not the best-looking nearby number. Use separate counts for wrong, missing and spurious fields. Report both correct expected fields / all expected fields and spurious fields so hallucinations aren't hidden by the denominator.
4. Break out results by relevant groups (language, noisy audio, dialect or recording format). Report the sample size and cases needing human verification; never use an unverified transcript amount to authorize payment.

| Synthetic case | Expected field | Result | Count |
| --- | --- | --- | --- |
| Wrong amount | `40 dollars` | `14 dollars` | wrong |
| Different word form | `40 dollars` | `forty dollars` | correct |
| Missing | `40 dollars` | no total | missing |
| Invented | no total | `40 dollars` | spurious |

For an authorized public podcast, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is one way to obtain text to score. It is not this scorecard, a measurement of any language or dialect, or a recommendation to upload private audio. Check the current pricing before any run. No service was run for these examples. For a single disputed number, use the [timed listening check](verify-spoken-numbers-against-timed-transcript.md).
