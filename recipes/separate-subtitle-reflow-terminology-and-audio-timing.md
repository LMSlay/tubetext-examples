# Subtitle QA: separate cue reflow, terminology and actual audio timing

If a long recording produces hard-to-read or badly split subtitles, do not assume every short cue is misaligned. Correcting names, changing line breaks, moving a subtitle boundary and restoring missing words solve different problems.

## Make a small review sheet first

Keep the original timecoded artifact and the exact authorized audio/video version. Select representative sections from the beginning, middle and end; note repetitions, terminology and fast dialogue. For each sample, independently record the audible words and their approximate time spans, then classify the defect.

| Symptom | What to compare | Smallest safe edit |
|---|---|---|
| Correct words and timing, awkward phrase across two cues | Adjacent cue text and reading order | Reflow line breaks, or regroup only after checking audible boundaries |
| Name misspelled consistently | Audio, approved spelling list and context | Correct the matched name in the text; preserve timestamps |
| Word or phrase absent | Actual audio and adjacent cue text | Restore only verified speech and allocate verified time |
| Words displayed ahead of or after their speech | Both audio and cue start/end | Adjust the affected cue, not the entire file by assumption |
| Source audio not available | File syntax and reading layout only | Mark timing and word coverage unverified |

Do not extend every cue until the end of a grammatical sentence. A sentence can legitimately span multiple subtitles. A longer cue can cover words from the next speaker or overlap a valid cue.

## Worked example (invented time coordinates)

Suppose the audio says “Meet Nora Vale today” between 10.0 and 12.4 seconds. Two cues display:

| Start (s) | End (s) | Text |
|---:|---:|---|
| 10.0 | 11.0 | Meet Nora |
| 11.0 | 12.4 | Vale today |

The wording is present, so it is not an omission. If listening confirms both cue spans, they can remain separate or be reflowed into a single 10.0–12.4-second cue if that fits the editorial rules. Extending only the first cue to 12.4 would overlap the second by 1.4 seconds. The two original cue rates are about 9.0 and 7.1 characters/sec (including spaces). These are illustrative calculations, not editorial limits.

If a different cue at 20.0–22.0 says “Visit Zelora” and a verified project terminology list says the spoken place is “Zelara,” edit that occurrence to “Visit Zelara” while preserving 20.0–22.0. Review similar spellings in context; a global replacement can corrupt unrelated terms. Keep the original file, spellings, and change log. A glossary is not proof of correct timing or complete speech.

For actual delivery, check positive durations, ordering, unintended overlaps, reading rate, line length, correct track/language and a playback sample after exporting. Choose thresholds to match the intended delivery and language. Preserve punctuation and speaker context; do not delete spoken terms simply to fit a line.

## Sources and tool boundaries

Blackmagic Design [documented](https://documents.blackmagicdesign.com/SupportNotes/DaVinci_Resolve_18.5_New_Features_Guide.pdf#page=22) configurable line length and manual caption editing in its Resolve 18.5 Studio beta guide; verify your installed version. [Rev's AI Glossary](https://support.rev.com/hc/en-us/articles/29350628420493-AI-Glossary) is a separate vocabulary feature for future English AI transcription orders, not AI captions or already-transcribed files; automatic language detection disables it. These are examples of distinct editor and recognition features, not an accuracy comparison.

[TubeText Podcast Transcript & Video to Text](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) returns text, timestamps, SRT and RAG chunks for supported inputs. [TubeText YouTube Transcript & Subtitles](https://apify.com/tubetext/youtube-transcript-fast/input-schema) offers timestamped captions and SRT. These are starting artifacts for your own editorial checks. Neither listing documents a custom glossary input, audio-verified cue endpoints, guaranteed long-video accuracy or a sentence-level reflow editor.

The table above uses synthetic text and coordinates; no actual media, API run or corrected caption output is implied.
