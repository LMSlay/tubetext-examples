# Transcribe the full podcast episode, not its trailer

A show link and a specific episode link answer different questions. A show link can return the newest items; use the full episode's own link when you need one particular interview or story.

## Check the episode before you start a batch

1. In Apple Podcasts, open the intended episode and copy its episode link, not the show link or the link to a trailer. The show's Play button is not an identity check: Apple can choose a trailer or prioritize a particular season depending on the show type. See [Apple's episode ordering guidance](https://podcasters.apple.com/support/3143-how-to-set-the-order-of-podcast-episodes).
2. If you have the publisher's RSS feed, check the item title, episode type, season and episode number when present, and the item's own enclosure. Apple distinguishes full, bonus and trailer episodes. A bonus can appear beside a full episode with the same episode number, so the number alone is not enough. If the type is missing or unclear, check the episode's description and audio before treating it as a full episode. See [Apple's episode types](https://podcasters.apple.com/support/825-how-to-create-an-episode).
3. If you already have a transcript export, compare its title, date, episode URL and duration with the intended episode before rerunning. Duration is a useful cross-check, not a unique identifier. If the URL or audio version is unclear, verify with the publisher's item first.

## Worked example (fictional)

| RSS item | Type | Season / episode | Duration |
| --- | --- | --- | --- |
| Season 2 preview | Trailer | 2 / not set | 1:24 |
| Interview with Mira | Full | 2 / 4 | 43:10 |
| Behind the interview | Bonus | 2 / 4 | 8:32 |

If you want the interview, select the second item. Neither the trailer's position nor the bonus's matching episode number identifies the full interview.

For audio you can access and are allowed to process, the [TubeText Podcast Transcript Store page](https://apify.com/tubetext/podcast-transcript) documents public Apple Podcasts episode links and shows output with title, episode URL, publication date and audio duration. Compare those fields to the intended item; the public example does not establish an episode-type filter or access to subscriber audio. If you already have the right transcript, reuse it. If you run a new job, check the [current pricing tab](https://apify.com/tubetext/podcast-transcript/pricing).

Related: [Troubleshoot a missing Apple Podcasts transcript](apple-podcasts-transcript-not-showing.md).

This is a static selection example, not an Actor run or a test of Apple Podcasts playback.
