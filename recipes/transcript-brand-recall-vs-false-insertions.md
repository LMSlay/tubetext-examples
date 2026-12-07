# Check whether speech-recognition hints add a brand that nobody said

If a transcript keeps misspelling a brand or guest name, test a phrase hint **on examples with and without the name**. A tool can catch more real mentions and at the same time invent new ones. This matters if you use transcripts to count sponsor mentions, pull quotes or find a product demo.

[Google Cloud's model adaptation documentation](https://docs.cloud.google.com/speech-to-text/docs/adaptation-model) describes that trade-off for phrase boosting: stronger boosts can reduce missed phrases and increase false recognition. It is not a guarantee about any other recognizer or about the best boost for your audio.

| Cue | Heard in the audio | Baseline text | Text with a strong hint |
| --- | --- | --- | --- |
| 00:14 | “Northberry ships on Friday.” | “Northberry ships on Friday.” | “Northberry ships on Friday.” |
| 00:38 | “I used Northberry last week.” | “I used Northbury last week.” | “I used Northberry last week.” |
| 01:06 | “North Bury is where we recorded it.” | “North Bury is where we recorded it.” | “Northberry is where we recorded it.” |
| 01:32 | “We recorded in the studio.” | “We recorded in the studio.” | “We recorded in the studio.” |

The fictional baseline got **1 of 2** brand mentions right, with **0 false brand mentions** in 2 controls. The stronger hint got **2 of 2**, but injected the brand once. A name alert would fire incorrectly at 01:06. Do not replace every near-match or let an episode title decide what someone said.

1. Freeze the same audio, cue ranges and approved spelling. Mark genuine names and plausible sound-alikes by ear before comparing. Evaluate an unseen segment as well as examples used to choose the hints.
2. Hold the model, language, segmentation and preprocessing fixed in a comparison. Count correct mentions, misses and false insertions separately. If capitalization is important for publication, score that separately from whether the name was spoken.
3. Keep the initial export. If a person checks one correction, preserve the source time alongside the edited reading copy. Review real audio before treating an inferred mention as a quote.

The [TubeText Podcast Transcript output](https://apify.com/tubetext/podcast-transcript#output-example) documents the `transcript` field and optional timed exports you can review. The phrase-hint comparison is downstream and not an advertised TubeText input. Use only recordings you are authorized to process, and see [current pricing](https://apify.com/tubetext/podcast-transcript/pricing) before requesting new runs.

The four cue rows are synthetic. Counts were checked offline; no model or Actor was run.
