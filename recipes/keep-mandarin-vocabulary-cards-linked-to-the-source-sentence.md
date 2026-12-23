# Keep Mandarin vocabulary cards linked to the source sentence

A transcript can tell a learner where a word appears. A useful vocabulary card must also retain the meaning in that particular sentence, and a way to return to the same recording. The same characters may have several pronunciations and meanings.

## Fictional source

The examples below are original Mandarin sentences, with invented times from a fictional practice recording named `practice-001-v1`. They are not transcribed from third-party videos.

| Segment start | Duration | Text |
|---:|---:|---|
| 0.0 s | 4.0 s | 明天你有空吗？ |
| 4.0 s | 2.0 s | 行，我们明天见。 |
| 8.0 s | 4.0 s | 那家银行几点开门？ |
| 15.0 s | 5.0 s | 我想先听一遍，再认真记下来。 |

These times identify a sentence or segment, not an exact word onset.

A study table could retain the following notes:

| Stable note ID | Target | Full reviewed sentence | Reading and meaning in context | Revisit |
|---|---|---|---|---|
| practice-001-v1-04-xing | 行 | 行，我们明天见。 | xíng · okay / agreed | source v1, 4 s |
| practice-001-v1-08-yinhang | 银行 | 那家银行几点开门？ | yínháng · bank | source v1, 8 s |
| practice-001-v1-15-jixialai | 记下来 | 我想先听一遍，再认真记下来。 | jì xiàlái · write it down | source v1, 15 s |

The first two cards must not collapse into one merely because both contain 行. Keep the word, complete context and meaning separate. Where appropriate, include the source page URL or authorized local media ID, the exact video part/version, and the playback offset. Do not claim a deep-link timestamp works on a particular player without verifying it.

## Export and review

1. Use the source's authorized captions where available, or a transcript of media you are permitted to process. Keep provenance so a reviewed caption is not confused with automatic speech recognition.
2. Review the sentence against the recording. A segment can contain half a sentence, two sentences, or filler words; its boundaries may need correction before making the card.
3. Preserve the exact original text; add pinyin and an English explanation only after checking the particular usage. If you produce a simplified or translated display copy, keep it separate from the source sentence. Leave uncertain readings or meanings pending.
4. Store a stable ID in the first field when exporting a text table for Anki. Include target, context, reading, meaning, source ID and time as separately mapped fields. The [Anki import manual](https://docs.ankiweb.net/importing/intro.html) explains text-file import. According to [Anki's editing guide](https://docs.ankiweb.net/manual/editing), its standard duplicate check uses the first field for the current note type. Check the import mapping and duplicate behavior on a new test deck before updating existing notes.
5. Avoid publishing other people's audio, video, subtitle files or learning decks without the needed rights.

## Where the transcript API fits

The [TubeText Bilibili Video Transcript input schema](https://apify.com/tubetext/bilibili-video-transcript/input-schema) documents optional `includeSegments`, yielding start, duration and text, plus optional subtitle exports. These can supply a time-linked draft for authorized recordings, but an ASR segment is not a verified vocabulary card. Its English summary option is not a line-by-line translation. It does not establish pinyin accuracy, a learner's vocabulary level, Anki integration or a spaced-repetition workflow.

This worksheet is a separate, hand-authored example for learners and educators, not an Actor output schema. No video was accessed, uploaded or transcribed, and no paid API or live Anki import was run.
