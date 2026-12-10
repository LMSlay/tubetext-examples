# Keep superseded transcripts out of current-answer search

A transcript timestamp tells you where someone said something, not whether the statement still applies. Re-transcribing an old recording does not make the advice current. A newer recording is not automatically a replacement either: the two sources may cover different versions, regions, or products.

## Mark what the update replaces

Keep the source URL and cue range for every searchable chunk. Store the recording or publication date separately from the date you imported the transcript. For a verified replacement, record which source or section it supersedes, the affected topic and version, and when the change took effect. Leave the state unknown when no authoritative source resolves the conflict.

For questions about what to do today, filter out superseded chunks for that topic and version **before** selecting the top matches. Keep old chunks available for explicit historical queries, and label them with the source date. If only superseded or unverified sources are available, say you could not verify the current instructions rather than silently dropping the filter.

## Quick check with two made-up clips

| Source | Cue | What it says | State for the same workflow |
| --- | --- | --- | --- |
| January webinar | 03:12 | Open Settings → Classic Export. | Superseded on March 1 |
| March update | 01:08 | Open Reports → Export. This replaces Classic Export for the same workflow. | Current |

Ask “Where do I export today?” The March cue should be eligible even if the January clip mentions “export” more often. Ask “Where was export in January?” The January cue should still be available as historical evidence. Finally, remove the March cue: the current-answer path should report that it cannot verify the current steps. If the March update only replaces one section, check that unrelated January cues remain eligible.

This is a static example, not a live index or a tested integration. If you start with a public recording, use a [public-video transcript](https://apify.com/tubetext/youtube-transcript-fast) as the text input, then keep the revision and scope information in your own index. [W3C PROV-O](https://www.w3.org/TR/prov-o/#wasRevisionOf) defines a relationship for linking revisions; it does not determine which product guidance is correct.
