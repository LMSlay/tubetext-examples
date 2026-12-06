# Check language detection before translating a short audio clip

If a brief Spanish quote produces text in another language, an English summary of that text won't repair the source. First determine whether the speech was misrecognized, the model was asked to translate, or the wrong clip was sent.

## Compare the same quote with and without context

1. Use a public or otherwise authorized recording and keep the exact source clip and its offset. Listen to it. Note the expected language only when known; names or writing systems alone do not establish it.
2. Compare the same quote inside a longer stretch of intelligible speech from the same speaker. Keep the model and task fixed. Padding short audio with silence is not the same as giving the model more speech. If the surrounding audio switches languages, use another clean sample or review the boundary by hand.
3. If your transcription tool supports a source-language setting, repeat the short clip once with the known language and **transcribe**, not **translate**. Check the quoted words against the audio rather than accepting a language label as proof. Keep the transcript and any translated notes separate.

## Static checks

| Test | What the result would suggest |
| --- | --- |
| 2-second excerpt is wrong, but the same words are correct in a longer same-language clip | Context warrants checking; this does not establish a universal minimum duration |
| 2-second excerpt becomes correct when the known source language is supplied | Auto-detection is a plausible contributor; the corrected words still need review |
| Both clips are wrong even though the output label matches the expected language | Check the decoded words, audio quality, and input selection |
| The output is English only when the task is set to translate | Different requested output; not evidence the source audio was English |

[OpenAI's Whisper README](https://github.com/openai/whisper#command-line-usage) documents separate language and task options for its own command-line tool. Its [language detection example](https://github.com/openai/whisper#python-usage) pads or trims input to a model window; that is not a minimum speech duration or a quality guarantee for another tool.

Maintained by the author of the [TubeText Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript). The Actor documents automatic language detection and timestamped output for podcast episodes. Use those timestamps to locate the quote; do not assume the Actor exposes the Whisper command-line flags, handles live dictation, or reports a reliable language for each snippet. No Actor or speech model was run for this fixture.
