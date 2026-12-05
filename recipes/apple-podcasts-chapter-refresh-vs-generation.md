# Apple Podcasts chapters not updating? Check the source before making new ones

First look at the chapter list in Apple Podcasts. A list marked **Automatically Created** is different from the list you publish in your episode description, feed or audio metadata. If your own revised chapters are already at the source, you may be waiting for a refresh, not missing a transcript.

## Worked example (fictional 24-minute episode, no live update)

You move “Pricing Examples” from 07:00 to 09:20 after checking the final audio. Your new description has these starts:

- 00:00:00 Opening
- 00:09:20 Pricing Examples
- 00:17:45 Closing Checklist

If the public feed’s episode description still has 07:00, the change hasn’t reached that source. If the feed now shows 09:20 but the player still jumps to 07:00, check that you’re playing the same episode and audio version and see whether the app has refreshed. The old jump alone doesn't tell you why it looks stale.

## What to check in order

1. **Find what you published.** Check the exact episode’s public description or its `<podcast:chapters>` file if you use one. For embedded chapters, inspect the released audio file instead. If you supply more than one, compare their timestamps; don’t assume an undocumented priority between conflicting sources.
2. **Check the version and label.** Free RSS and subscriber audio can have different starts or chapter settings. Compare the same version. If you used a native auto-generated list, Apple documents a TXT download you can edit and use as a starting point.
3. **Verify the result.** Apple says changes in the RSS feed or episode description are picked up on a subsequent feed crawl and advises contacting support if more than 24 hours have passed. This isn't a promise that changes appear immediately. Once the list changes, tap the edited chapter and listen at the jump.

See [Apple Podcasts for Creators: Chapters](https://podcasters.apple.com/support/5482-using-chapters-on-apple-podcasts). If you need to rebuild a missing set of chapter times for authorized audio, use the existing timed transcript first. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) documents timed exports for supported podcast links. It does not publish chapters or refresh Apple’s feed cache; check its [pricing](https://apify.com/tubetext/podcast-transcript/pricing) before a new run.
