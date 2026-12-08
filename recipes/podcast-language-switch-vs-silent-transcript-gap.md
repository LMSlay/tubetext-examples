# Check for a language switch before calling a transcript gap silent

A missing block of transcript text is not a measurement of silence. A [reported podcast workflow](https://github.com/ttlequals0/MinusPod/issues/1186) showed a practical example: the English language setting was pinned, and parts of a downloaded episode with French speech did not receive a useful transcript. A short filler line can hide the same kind of gap.

## Inspect the exact audio version

1. Record the audio version and transcript version you actually compared. A second download of a podcast can have a different insert, so timestamps from that copy are not proof of what happened in the first one.
2. Listen to the exact window in an authorized copy. Mark it as quiet, music, speech, or not checked. Do not treat the absence of text as evidence of the first two.
3. If speech is confirmed but the words are missing or wrong, preserve the original transcript and review that window. Where your own tool supports it, try autodetection or a known language on that short window and listen back. Changing a setting does not itself establish accuracy. [Whisper documents lower-level language detection](https://github.com/openai/whisper#python-usage); one language decision is not proof that the whole episode uses that language.
4. If a corrected clip begins at 01:12 and its first usable cue begins at 00:03, the cue begins at 01:15 in **that same audio copy**. A different audio revision may need different offsets.

| Synthetic evidence | Record |
| --- | --- |
| No cues, listened and found quiet | Confirmed quiet in this copy |
| No useful cues, listened and heard another language | Speech present; language or caption coverage needs review |
| No cues and the audio was not checked | Unknown |
| A different download had words at the same time | Audio version mismatch; not a correction |

If you are using [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript), compare the transcript against the media version you supplied or retrieved. This is a verification checklist, not a live Actor run or a promise of per-window language detection, audio editing, or perfect coverage.
