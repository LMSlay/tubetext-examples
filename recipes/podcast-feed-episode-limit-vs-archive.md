# A podcast RSS episode limit is not the size of the show archive

If a feed contains only the latest episodes, raising a transcription batch limit cannot restore the older entries that the host isn't serving. For example, [Buzzsprout's Episode Limit setting](https://www.buzzsprout.com/help/50-limit-the-number-of-podcast-episodes-in-itunes) controls which episodes it exposes in RSS. That is separate from the number an importer or transcription tool asks to process.

## A fictional archive with 120 episodes

| What you checked | Count | What it proves |
| --- | ---: | --- |
| Publisher's authorized archive inventory | 120 | Known episodes in the supplied archive |
| Current public RSS feed | 20 | This snapshot exposes 20 episodes |
| Consumer requests up to 50 episodes from the feed | 50 | A processing limit, not 50 discovered episodes |
| Matching verified transcripts for the 20 visible episodes | 16 | Four visible episodes still need a transcript check |

If the IDs match, **100 archive entries aren't in this feed snapshot**. That does not mean the other 100 episodes have no transcript, have been deleted, or are allowed to be processed as public audio. Check the correct episode list and media rights before calling anything missing. A podcast app can also keep previously seen episodes locally; don't use that shelf as evidence of what the feed currently serves.

Save two separate queues: visible episodes without a matching transcript, and archive episodes without a verified source. Reuse existing transcripts for the same recording first. For the rest, use a verified supported authorized episode URL or the publisher's permitted archive export rather than guessing media URLs or expanding an unrelated feed. Don't change the live RSS feed just to help one import without checking the downstream listener impact.

[TubeText’s Podcast Transcript input](https://apify.com/tubetext/podcast-transcript/input-schema) documents a newest-first `maxEpisodesPerPodcast` on list inputs and single-episode links separately. A larger value does not by itself increase the feed's visibility. For missed releases from a feed that changes over time, see [latest-episode schedule coverage](podcast-latest-episode-schedule-coverage.md). Only a static example; no Actor run or live feed was changed.
