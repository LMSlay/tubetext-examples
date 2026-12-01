# Two podcast episodes share the same audio URL, but only one appears in Apple Podcasts

If an RSS feed lists two different episodes and Apple Podcasts shows just one, compare the episodes' **enclosure URLs** before checking transcripts. Apple says it ignores duplicate enclosure URLs. Giving the items different titles or GUIDs does not make the shared URL unique.

## Check the source feed

For each affected RSS `<item>`, record its title, `<guid>`, and the main `<enclosure>` attributes: `url`, `length`, and `type`. Compare the complete published URLs, not only their filenames. If both URLs are identical, check the intended recording for each item with the publisher or host.

| Fictional RSS item | Episode GUID | Main enclosure |
| --- | --- | --- |
| Episode 41 | `demo-ep41` | `https://example.com/audio/ep41.mp3` |
| Episode 42 | `demo-ep42` | `https://example.com/audio/ep41.mp3` |

In this example the second item mistakenly points to episode 41. If you own the feed, update episode 42's enclosure to its correct authorized media file, with the corresponding byte length and MIME type. Keep its existing GUID. Recheck the live RSS and Apple Podcasts after the feed refreshes; do not guess which item Apple will ignore. If you do not own the feed, send the two item IDs and matching URLs to its publisher.

## Avoid creating a second wrong transcript

If you already transcribed the shared URL, do not label that output as episode 42 just because the RSS title says so. Keep it with the recording it actually matches. Only process the corrected public episode or its authorized media if a matching transcript is still missing. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) can process supported public podcast sources; it does not repair a publisher's RSS feed. This is a static example, not a live Apple Podcasts or Actor test.

Sources: [Apple Podcasts RSS requirements](https://podcasters.apple.com/support/823-podcast-requirements) · [Apple Podcasts feed validation](https://podcasters.apple.com/support/829-validate-your-podcast) · [Apple's RSS guide on stable GUIDs](https://help.apple.com/itc/podcasts_connect/en.lproj/static.html).
