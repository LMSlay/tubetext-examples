# Check an Apple Podcasts episode's explicit flag before redoing its transcript

An explicit badge on a show page does not tell you whether one particular episode is marked explicit. [Apple's guidance](https://podcasters.apple.com/support/5440-explicit-content) says an explicit show passes that label down unless the episode is specifically marked not explicit. An explicit individual episode can also make the show page display a badge.

## Check the exact episode first

1. Open the exact episode, not the show landing page. If you own an RSS-delivered show, compare `<itunes:explicit>` at the channel level and on that episode's item; record a missing item tag separately from an explicit `false`.
2. Check whether the listener has content restrictions enabled. Apple's guidance says listeners with such restrictions can read transcripts for episodes that aren't marked explicit. Treat restrictions as a possible explanation for one listener's view, not proof that a transcript file is missing.
3. If the episode is legitimately marked clean and the symptom persists, check that it has a transcript in the intended language. If supplying your own transcript, verify that it matches the published audio. Don't relabel explicit audio to work around listener restrictions.

### Synthetic example

A show is marked explicit. Episode A is actually clean and explicitly marked `false`; episode B has no episode-level override. A listener troubleshooting A should not conclude from the show's badge that A is blocked. For B, confirm the inherited label and listener restrictions before spending money on a new transcript. Neither label proves that an accessible transcript exists.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is a separate export option for supported public sources, not a way to change Apple's rating, publish transcripts, or bypass access controls. No Apple account or Actor run was used in this example.
