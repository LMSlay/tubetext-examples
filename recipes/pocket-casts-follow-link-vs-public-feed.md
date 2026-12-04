# A Pocket Casts share link is not an RSS feed

If someone sends a `pca.st` episode link, keep it as a listener link. For a transcript workflow, separately identify the publisher's public episode or RSS feed. Don't paste a listener link into an importer that only documents RSS or Apple Podcasts inputs.

| What you have | What to try |
| --- | --- |
| A share link for a single episode | Check the show title and exact episode. Use the publisher's site to find its corresponding public feed and match the item by title and date. |
| A share link that starts playback at a timestamp | Preserve it for reference, but check the original episode and keep that offset separately. It isn't an RSS feed or proof that your transcript starts there. |
| A public feed on the publisher's site but nothing in Pocket Casts search | Treat directory visibility and source availability as different checks. Verify the episode exists in the feed rather than assuming it isn't available. |
| A private or membership feed | Stop this public-source workflow. Don't paste the URL into someone else's importer or share it as a troubleshooting example. |

[Pocket Casts sharing help](https://support.pocketcasts.com/knowledge-base/sharing-podcasts-and-episodes/) describes the app's short links and notes that it may classify a public feed as private in its own directory. Its [submission guide](https://support.pocketcasts.com/knowledge-base/submitting-podcasts/) treats RSS and Apple Podcasts links separately from player links and describes other reasons search may not find a show. These checks don't change anyone's listing or make a private show public.

For instance, if the feed contains a trailer and a similarly titled full episode, select the exact matching item rather than the newest one. Prefer an authorized transcript the publisher already supplies. If it is missing and the media is supported, the [TubeText Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript) can start with the documented RSS or exact Apple Podcasts episode input. A feed-level input can cover more than one episode: check its selection options before submitting. No Pocket Casts listing, private feed or Actor was used for this guide.
