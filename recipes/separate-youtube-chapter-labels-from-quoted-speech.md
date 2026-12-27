# Separate YouTube chapter labels from quoted speech in a transcript index

A chapter title can be a useful navigation hint without being something the speaker actually said. If you are preparing a source-linked research library, keep chapter metadata and caption text separate, even when both appear together in a video transcript panel.

[YouTube's chapter help](https://support.google.com/youtube/answer/9884579?hl=en) explains that a creator may supply chapter titles or allow automatic generation, and that chapter markers can appear in transcripts. Neither origin makes the chapter title a verbatim quote. [YouTube's transcript help](https://support.google.com/youtube/answer/15930243) separately describes following the caption text.

## Acceptance checklist

1. Record the video ID, observed version/time, caption language and source. Keep chapter titles, intervals and whether their origin was confirmed as metadata, not speech.
2. For a chapter-only search hit, retrieve the authorized transcript interval that overlaps the chapter. Use the actual caption timestamps, including nearby context. Do not copy the title into the body text or treat it as spoken.
3. If the transcript mentions the same topic without using the title's wording, cite a supported paraphrase, not a quotation of the title. If the text contradicts the title, preserve the distinction.
4. A caption with the exact phrase is a **candidate quotation**; listen to the corresponding source in the appropriate language before publication. A translation, auto-caption or ASR can differ from the original speech.
5. If the relevant interval or language is unavailable, the claim is unverified. Do not infer that nothing was said or that the chapter was fabricated.

## Fictional evidence examples

All titles, snippets and times below are invented. The source video has not been retrieved or played.

| Chapter interval and title | Caption evidence in interval | Decision before checking audio |
| --- | --- | --- |
| 00:00–00:25, “Introduction” | 00:08 “Let's begin with the setup.” | Topic summary, not a quote from title |
| 00:25–00:50, “Free forever” | 00:31 “The trial ends after seven days.” | Contradiction risk; retain actual caption statement |
| 00:50–01:15, “Export checklist” | 00:56 “Export checklist: include headers.” | Candidate quote; verify audio/context |
| 01:15–01:40, “Pricing” | No accessible caption interval | Unknown |
| 01:40–02:05, “Platform migration” | Translated subtitle only, original audio not checked | Translation/paraphrase candidate; not original-language quote |

These five synthetic intervals yield one supported topic summary, one potential contradiction, one candidate quote, one unknown and one translation-only candidate. **Zero are verified spoken quotations**, because no original audio was checked. The chapter list is still useful for locating material, including a topic with no accessible caption.

## Existing TubeText fields

For authorized video material, [TubeText's YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast) documents caption or AI transcript output. Its [output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) includes `videoId`, `url`, `status`, `language`, `source`, `transcript`, `timestampedText`, optional `srt` and `chunks`. Keep the source marker and language attached to each excerpt. If status is not successful, leave the speech evidence unresolved instead of generating it from the chapter.

The published schema does not establish a chapter-title provenance field or an audio-verified quote flag. Collect chapter metadata independently from authorized material when relevant; never infer authorship or a speaker's exact words from a generated title.

For a knowledge index, make the chapter title a retrieval-only attribute and show the matching timed excerpt as the evidence. Include direct source links and preserve uncertainty. Respect content rights and access restrictions. Transcript, Actor Start and optional AI processing charges can apply; consult the current [pricing page](https://apify.com/tubetext/youtube-transcript-fast/pricing).

This is a static, fictional evidence checklist, not a live Actor test, a claim that all captions are accurate or a way to change another creator's chapters.
