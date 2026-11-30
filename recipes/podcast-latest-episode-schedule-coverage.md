# Check what a “latest episode” podcast schedule missed

A daily run set to transcribe one episode from a feed is useful for a sample. It isn't a guarantee that every release will be transcribed. If two episodes appear between two successful runs, the newest one can take the only slot. An outage or a feed that limits how much history it exposes can also leave gaps.

## Check the feed before backfilling

1. Save the last observed feed inventory or use a publisher's release list. Match episodes by the feed's stable episode identifier where available, not just by similar titles. Compare that list with delivered transcript rows.
2. Separate episodes with an existing transcript from episodes still missing or failed. A current feed alone can't prove what it showed while your monitor was down.
3. For a definite gap, submit only the verified public Apple Podcasts episode link or other supported authorized audio link. Review the [current event pricing](https://apify.com/tubetext/podcast-transcript/pricing) first. Backfilling the whole show can process more audio than you need.

**Fictional schedule:** The Monday run covered episode A. The show releases B at 10 a.m. and C at 4 p.m. Tuesday. The next daily sample sees C as the newest. The feed inventory and output comparison show B still needs review; it is not covered just because the scheduled run succeeded. If B already has a publisher transcript for the correct recording, reuse it rather than transcribing it again.

[TubeText’s Podcast Transcript input schema](https://apify.com/tubetext/podcast-transcript/input-schema) describes `maxEpisodesPerPodcast` as newest-first for feeds or Apple show links, ignored on single-episode inputs. It describes `onlyNewEpisodes` as tracking previously transcribed episode links per feed and allowing retries of failures. Use it to reduce repeat processing; don't use it as proof of complete coverage or assume the Actor will find any episode no longer listed in the feed. For archive coverage, track the gap separately from the maximum number requested on each run.

This is a static example, not a tested schedule or an Actor run.
