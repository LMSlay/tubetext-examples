# Check whether a long transcript lost its speaker labels near the end

A long recording can have a complete transcript but incomplete speaker labels. Check the transcript and the speaker timeline independently before you export chapters or assign quotes to a speaker.

1. **Use one clock.** Compare media duration, transcript timestamps and speaker-turn timestamps in seconds from the same source start. If you checked a separate clip, add its source offset to its clip-relative times before comparing.
2. **Pick spoken anchors.** Choose a passage near the start, middle and end where speech is audible. At each anchor, check separately whether the words are present, whether the time points to the right passage, and whether there is supported speaker attribution. A label on the last cue is not required if the recording ends in silence.
3. **Inspect overlap instead of guessing.** If two people speak at once, a single exported label may hide the overlap. Keep supported overlapping turns or mark attribution uncertain; don't make up a new speaker.
4. **Check the final file.** A request for timestamps and speaker labels does not prove both fields reached the output. If the words survived but the speaker layer stopped, keep the words and flag the affected spoken range. Don't identify speakers from the gaps.

| Synthetic check | Result | Decision |
| --- | --- | --- |
| 7-hour file, clear speech at 6:45, words present, no turns after 5:58 | Speaker tail missing | Preserve text, flag speaker coverage gap |
| 7-hour file, last speech at 6:56, silence to the end | Last turn at 6:56 | Not a missing tail by itself |
| Two turns overlap at a late cue; export labels only one | Speaker attribution ambiguous | Inspect the turn timeline, don't force a name |
| 30-minute excerpt starts at source 6:30; cue at excerpt 00:15:08 | Source time 6:45:08 | Compare after translating the clock |

See the reported [long-recording truncation](https://github.com/NVIDIA-NeMo/Speech/issues/16448) and [options accepted without expected labels](https://github.com/NVIDIA-NeMo/Speech/issues/16792). These cases are checks, not benchmarks or guarantees for any engine. For TubeText's [Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript), look at the current input schema and pricing before enabling optional speaker labels; this example did not run an Actor.
