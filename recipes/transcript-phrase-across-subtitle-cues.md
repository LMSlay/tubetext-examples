# Find a transcript phrase split across two subtitle cues

A phrase can be spoken continuously even when a caption line ends halfway through it. If you index each subtitle cue as a separate document, an exact-phrase query can miss the phrase at that boundary.

## Reproduce the difference without requesting a transcript

| Cue | Start–end | Text |
| --- | --- | --- |
| A | 00:10.000–00:11.600 | keep the |
| B | 00:11.600–00:13.200 | original captions |

With [SQLite FTS5 phrase matching](https://sqlite.org/fts5.html#fts5_phrases), indexing these as two separate rows does not return either row for `"the original"`. Indexing a third row that joins A and B as `keep the original captions` yields a match on that joined row. This is a synthetic local test, not a recommendation to replace the original cues.

## Preserve evidence for the hit

- Keep the original cue IDs and times. Index a short joined search window only for compatible neighboring cues in the same source, track, and language. Do not join across a large gap, different speakers when known, or separate clips just to produce a match.
- Return both cue IDs. Link to the start of the first matched cue, here 00:10.000, and show that the match spans both. Do not claim this is the exact word onset unless you have word-level timing.
- Overlapping search windows may emit the same hit more than once. Collapse identical matches using source, track, normalized query and the matched cue range, not window row ID. Keep distinct occurrences. [WebVTT defines cue bounds](https://www.w3.org/TR/webvtt1/#webvtt-cue-timings); they can overlap and do not by themselves prove speech continuity.

If you use timestamps from [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast), apply this in your own index after checking the returned track. It does not imply that TubeText implements phrase search or has been tested on your videos.
