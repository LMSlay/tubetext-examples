# Check Apple Podcasts timestamps in both free and subscriber audio

A listener can open one episode and hear the public RSS cut, while a subscriber hears a linked ad-free cut. [Apple's subscription guide](https://podcasters.apple.com/support/899-set-up-your-show-for-a-subscription) documents how creators link those two audio files. If they differ, a timestamp that works in one cut can land on the wrong sentence in the other.

## Check each cut before using a timestamp

1. If you manage the show, confirm the two audio files on the episode's details page in Apple Podcasts Connect. Label your review copy `Free RSS Audio` or `Subscriber Audio`. [Apple's timed-links guide](https://podcasters.apple.com/support/5536-links-on-apple-podcasts) also distinguishes those versions in its custom-link workflow.
2. Locate the same spoken phrase in both authorized copies. Record one time per version and check another phrase after the next break. For instance, a 30-second ad before a quote and a 45-second ad later would make the free cut 30 seconds ahead of the ad-free cut at the first quote and 75 seconds ahead after both ads.
3. Choose the audience before sharing. Verify a public timestamp in the version available to a free listener. If you publish a subscriber timestamp, label it clearly. If the ad-supported audio changes by listener or playback date, use the episode link and a searchable phrase when a single timestamp cannot be verified for everyone.

| Fictional evidence | Free RSS Audio | Subscriber Audio |
| --- | ---: | ---: |
| Guest introduces the topic | 02:10 | 01:40 |
| Guest gives the second example | 09:35 | 08:20 |

If you need a new timed transcript for an authorized public episode, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) accepts public Apple Podcasts episode links and supported audio sources. Review the output against the version you intend to cite. The public link is not access to the subscriber file. The example is fictional; no subscriber content was accessed and no Actor was run.
