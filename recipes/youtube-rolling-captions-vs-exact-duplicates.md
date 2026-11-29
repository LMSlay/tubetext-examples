# When growing captions repeat text in a search index

I maintain TubeText. This is a synthetic caption fixture and a documentation check, not a run on a YouTube video.

If captions look right in a player but the same sentence appears several times in your search results, compare the **text and timing of adjacent cues** before dropping any text. A later cue may show earlier lines again and add new ones. That is different from receiving the exact same cue twice. [A caption reader reported this distinction](https://github.com/Immortal-Protocols/lastbook/issues/540).

| Start | Duration | Caption lines |
| --- | --- | --- |
| 1 s | 2 s | A |
| 1 s | 2 s | A |
| 3 s | 2 s | A, B |
| 5 s | 2 s | A, B, C |
| 8 s | 2 s | A |

[TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents `deduplicateExactCaptions` for adjacent parsed YouTube caption cues with the same text, start and valid positive duration. On this fixture, only the second row meets that rule. The growing cues have different text and timing. The last A has a new timestamp and may be speech repeated on purpose. The option does not repair timings or transform AI transcript segments.

For a search or chat index, keep the original timing and caption rows. If you can verify that rows 1, 3 and 4 are the same growing display, you can create a separate index text `A B C` for that stretch, retaining the contributing source intervals. Test a sliding control (`A`, `A B`, `B C`) and a deliberate repeat before changing your ingestion rules. Don't use a global text-uniqueness filter or infer time for an individual word from the cue's start. If you regenerate the index, do not re-transcribe solely to change the text you index. This fixture does not establish how to normalize every caption stream or distinguish overlapping speakers.
