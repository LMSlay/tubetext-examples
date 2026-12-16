# Check rolling WebVTT captions before publishing a readable transcript

Use an approved WebVTT file to prepare a plain-text transcript for a library guide. Keep the original captions for playback. Avoid uploading institutional media to a converter unless that service is approved for the material.

1. Parse the WebVTT structure rather than deleting everything that looks like a timestamp. Keep cue text and meaningful speaker changes. Leave file headers, comment blocks and styling syntax out of the readable output, but keep the original timed file untouched.
2. Look for rolling updates, where the same displayed cue grows over adjacent frames. For example, an overlapping update from “The library opens” to “The library opens at nine” can become one line if playback or source metadata confirms it is one utterance. Overlap and similar text flag a candidate; they do not prove it is a duplicate.
3. Include counterexamples in a local test: a repeated phrase after a pause, a speaker echoing another speaker, and two overlapping but different lines. Keep these in the transcript. If the source is ambiguous, leave the lines in and flag them for review rather than silently dropping speech.
4. Preview the saved transcript in its destination, such as a LibGuides transcript section. Compare the first and last passages, speaker transitions, intentional repeats and any merged segments against the caption file and media. The plain-text transcript supplements the synchronized captions; it doesn't replace them.

Inspired by [LibA11y #1](https://github.com/yarnetsky/LibA11y-gitbook/issues/1). Nine synthetic merge-decision checks covered reviewed rollover, speaker changes, pauses, ambiguity and source preservation. This did not run a real WebVTT parser, validate any converter's privacy behavior or publish to LibGuides.
