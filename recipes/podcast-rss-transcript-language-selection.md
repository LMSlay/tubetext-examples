# Check which transcript a podcast app picked before regenerating it

A podcast can publish two good transcripts and still show the language a listener did not expect. Check which file the app selected before you run transcription again.

## Example: English WebVTT and Spanish JSON

In the RSS item for one episode, the publisher links to two transcripts:

```xml
<podcast:transcript url="https://example.com/episode-en.vtt"
    type="text/vtt" language="en" rel="captions" />
<podcast:transcript url="https://example.com/episode-es.json"
    type="application/json" language="es" rel="captions" />
```

[Podcasting 2.0](https://podcasting2.org/docs/podcast-namespace/tags/transcript) allows multiple transcript links. If a link has no language attribute, its declared language defaults to the RSS feed's language.

In the examined AntennaPod source, the [RSS parser](https://github.com/AntennaPod/AntennaPod/blob/f9d61a98ee5484fb2dcfc6f543b3c761a7889040/parser/feed/src/main/java/de/danoeh/antennapod/parser/feed/namespace/PodcastIndex.java) passes the URL and MIME type to the [selection method](https://github.com/AntennaPod/AntennaPod/blob/f9d61a98ee5484fb2dcfc6f543b3c761a7889040/model/src/main/java/de/danoeh/antennapod/model/feed/FeedItem.java), which prefers [JSON over VTT over SRT](https://github.com/AntennaPod/AntennaPod/blob/f9d61a98ee5484fb2dcfc6f543b3c761a7889040/model/src/main/java/de/danoeh/antennapod/model/feed/TranscriptType.java). That method doesn't compare language. Applied to the synthetic pair above, it selects the Spanish JSON URL in either tag order. That is a source-code example, not a test of an installed version or another player.

## Check the episode before paying for another transcript

1. Find the RSS item for the affected episode. Note each transcript URL, MIME type, and language. Follow the URLs and inspect the returned bodies; a login page at a transcript URL is a delivery problem.
2. Note the exact player and version. Reload the feed if supported and compare a recognizable line or timed cue with what the player shows. If you control the feed, use a test episode to try the intended track on its own first, then add the alternate track and check again. Keep the language labels accurate.
3. Regenerate only if the file itself is missing or wrong for the audio. A new English VTT at the same link won't fix a player that is selecting the Spanish JSON.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is an upstream option for producing a transcript for an RSS or Apple Podcasts episode. It does not choose what another player shows. No Actor run or player installation was used here.
