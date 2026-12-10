# Test a transcription glossary with words that should stay absent

A podcast guest list or a product glossary can help a recognizer spell an unusual name. It can also steer the recognizer toward that name when someone said a similar word. Don't use a glossary hit as proof that the word was spoken.

[Google Cloud's speech-adaptation guide](https://docs.cloud.google.com/speech-to-text/docs/adaptation-model) describes this tradeoff: stronger phrase weighting can recover missed terms and also produce more false matches. This is about an engine's supported hint feature, not a promise that every transcription API accepts a glossary.

## Use both a positive and a negative sample

These fictional clips show a useful two-case check:

| Verified speech | Desired output | What to count |
| --- | --- | --- |
| “We spoke to Mai after the demo.” | Recognize the guest's name as “Mai.” | Correct detection of a glossary term. |
| “My notes are on the desk.” | Keep “My”; don't substitute “Mai.” | False glossary match if “Mai” appears. |

Choose authorized excerpts and have a reviewer listen before scoring. Compare the same audio, same engine settings and same human reference, changing only the glossary. Keep a no-glossary baseline. Count missed names and false names separately; if both counts rise or the effect is mixed, don't collapse them into a positive score. Include otherwise similar clips in which none of the glossary words are present.

For a transcript that's already delivered, prefer a verified correction to a global find-and-replace. Keep the original segment timestamp, and flag uncertainty when the audio doesn't support a specific spelling or identity.

This is a paper example, not a provider benchmark or a TubeText feature claim. See also [verify technical terms against speech](verify-caption-technical-term-without-changing-speech.md).
