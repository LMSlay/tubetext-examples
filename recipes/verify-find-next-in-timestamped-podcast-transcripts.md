# Verify Find Next in a podcast transcript without moving playback

A search result that opens the first matching cue is useful, but editing or research often depends on finding the second occurrence. [Better Podcasts #113](https://github.com/johnymontana/better-podcasts/issues/113) reports that readers currently have to leave the transcript to search again. You can test the reader with the transcript you already have.

1. Use a small timestamped transcript with a phrase that appears twice: once within one cue and once split across neighboring cues. Put the two hits at distinctly different playback times.
2. Index the document's text in reading order. If you normalize case or punctuation, keep a map back to the original text spans and cue IDs. A cross-cue phrase is one occurrence with two spans, not two occurrences. Don't join across a real discontinuity or between different episode records.
3. Test Next and Previous independently of Play. Moving among hits should update the highlight, not seek the audio. If playback is explicitly requested, confirm that the cited cue and audio revision still match. A plain-text transcript can support navigation without offering a time jump.
4. After a document revision or query change, recompute matches rather than reusing stored offsets. A zero-hit result should clear stale highlights and leave the player's position unchanged.

| Synthetic fixture | Expected |
| --- | --- |
| `blue folder` in one cue and `blue` / `folder` in two adjacent cues | Two hits, in reading order |
| Next from the first hit while audio is paused | Shows the second hit without changing playback position |
| Revised text removes the only hit | Zero matches, old highlight cleared |
| Offline saved plain text has a match, but no cue times | Searchable; no timing claim or seek action |

[TubeText Podcast Transcript's output schema](https://apify.com/tubetext/podcast-transcript/output-schema) documents timed output that can serve as an input to your own reader. This checklist does not add search to a player or correct timestamps after the source audio changes. Examples are static; no player or Actor was run.
