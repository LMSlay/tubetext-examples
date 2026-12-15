# Index existing subtitles with playback timestamps

Start with the approved SRT or WebVTT for the exact recording you intend to search. Renaming the file to plain text may get past an upload filter, but it won't turn timecodes into usable video links.

## Keep two views of every chunk

- **Searchable text:** Parse the subtitle format first. Exclude timing rows, file headers and metadata blocks such as WebVTT NOTE, STYLE and REGION. Extract explicit speaker labels, if present, before removing presentation tags. Don't strip non-speech annotations that matter to your task, and don't guess a speaker. Avoid treating text that merely looks like metadata inside a cue as a file-level block.
- **Playback evidence:** Store the recording and revision, the chunk's start and end in milliseconds, and the source cue IDs. If a file has missing or reused cue identifiers, use stable IDs derived from the cue's position within that exact revision. Keep the original file unchanged.

Join neighboring cues when a sentence crosses a cue boundary, but keep the mapping to each contributing cue. Split across large time gaps rather than presenting separate moments as one quote. For overlapping cues, use the earliest start and latest end of the contributing cues for the chunk; the last cue by start time may end earlier than another cue. The chunk start locates the excerpt, not the exact time of each word.

| Fixture | What to verify |
| --- | --- |
| One sentence across two cues | Search returns the sentence without timing text, and both cue IDs are retained. |
| Same phrase twice in one recording | The links still point to two different occurrences. |
| Overlap and explicit speakers | Both passages survive with their own speakers and cue IDs; the chunk covers both ends. |
| Malformed cue or wrong video revision | Flag the mismatch; don't silently invent a timestamp or link to a different cut. |

Run one search for text near the very end of the recording as well as near the start. Open the actual viewer from each result and confirm the cited words are there. If a platform can't open at a timestamp, show a copyable time and the recording link separately. If a player uses different cuts or a different clock, fix that mapping before trusting retrieval results.

[RAGFlow issue #23671](https://github.com/infiniflow/ragflow/issues/23671) documents the limitations a user reported when renaming subtitle files for plain-text ingestion. This is a static QA guide, not a claim of native RAGFlow support or a hosted lookup test.

*TubeText*
