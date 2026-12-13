# Compare transcription and speaker coverage on one mixed audio track

When game audio, a microphone, and voice chat are already mixed together, a transcript can get the words right and still assign them to the wrong speaker. Compare text, seek times, and speaker attribution separately on the same audio before choosing a tool.

## Run a small matched pilot

1. **Lock the input.** Use an authorized recording and the same source revision and time spans for every option. Include clean single-speaker audio, background noise, overlapping speech, and language switches. Don't give one tool isolated stems if the real workflow only has a mixed track.
2. **Mark a reference by listening.** Note key terms and time bounds. Mark distinguishable voices with neutral labels, and flag uncertain or overlapping spans rather than guessing names. Decide whether the output needs word-level seek points or whether sentence times suffice.
3. **Score each output.** Check whether the words and terms are correct, whether seeking lands on the spoken word, and whether the speaker is right. A missing result is not silence. If overlap matters, explicitly test whether both speakers are represented; a single plausible label isn't enough. Inspect the export you actually plan to use, not just the preview.
4. **Compare complete cost and time.** Include failed attempts and reviewer time in the evaluation. Divide comparable total cost by minutes that meet the agreed requirements; also show attempted minutes. When nothing passes, report that the ratio is undefined. Measure elapsed processing time on the actual hardware for local options.

## Fictional example

On the same 12-minute sample, A costs $0.18 and 6 minutes pass, or $0.030 per accepted minute. B costs $0.25 and 10 minutes pass, or $0.025 per accepted minute. These are fictional all-in figures, not provider prices. If two-speaker overlap is mandatory and both options fail that control, neither is acceptable for that purpose.

[Fireshare's public evaluation request](https://github.com/nicojeske/fireshare/issues/6) is an example of why a mixed-track pilot should include gaming terminology and word timing, not just clean speech. The [TubeText Podcast input schema](https://apify.com/tubetext/podcast-transcript/input-schema) describes beta speaker labels inferred from wording and turn-taking. It explicitly notes that two voices inside one sentence may receive one label. Treat those labels as a draft, not overlap separation. Do not send a private conversation to a cloud service unless its processing is authorized.
