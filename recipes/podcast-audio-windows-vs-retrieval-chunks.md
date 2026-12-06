# Separate podcast audio processing windows from retrieval chunks

A long episode can be split while recognizing speech, split again into search excerpts, and then summarized in still another grouping. These are different boundaries. Changing how many words go into a search chunk does not necessarily change how the audio is recognized or what a summary contains.

| Layer | Boundary | What to verify |
| --- | --- | --- |
| Speech processing | A time window in the recording | Words and timing at the join; offsets back to the full episode |
| Retrieval index | A range of transcript words or segments | Enough surrounding context; episode identifier and time range retained |
| Summary | The set of excerpts actually passed to the summarizer | The requested answer or action is supported; the prompt and selection are recorded separately |

## Synthetic boundary check

Suppose the first part ends near `10:00`. The host starts “don't publish...” before the boundary and finishes “...until Friday” just after it. Verify both halves against the original audio and keep the episode offsets. If the search excerpt contains only “until Friday,” expand the excerpt or fetch the adjacent transcript range before using it as evidence. Shortening or merging text chunks won't repair missing recognized words. Conversely, if all words exist in the original transcript, rebuild the text excerpts without redoing speech recognition.

Preserve exact timestamps on the underlying segments. A search excerpt can carry a start/end range, but its first displayed word does not prove a precise per-word timestamp. Don't pad gaps with invented text, and don't send private audio or transcripts to another system without authorization.

Maintained by the author of the [TubeText Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript). Its docs describe internal audio splitting and a separate word-based AI/RAG chunk-size option, plus timestamped outputs. The latter is not a switch for the speech recognition window or a per-duration model preset. The example above is synthetic; no Actor, model, or index was run for it.
