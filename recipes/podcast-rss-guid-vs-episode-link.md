# A podcast GUID is not necessarily its episode link

If an RSS episode ID looks like a URL, don't use that string as the source of your transcript. The [RSS 2.0 specification](https://www.rssboard.org/rss-specification#ltguidgtSubelementOfLtitemgt) says that a GUID with `isPermaLink="false"` is an identifier, not a URL you can assume is usable. When the attribute is absent it defaults to true, but even a valid episode permalink is a page, not the audio file.

| Field | Use it for | Don't assume |
| --- | --- | --- |
| `guid` | Matching the episode identity between snapshots | It can be opened, or it identifies one unchanged cut of the audio |
| Item `link` | The episode page you can cite | It serves media or a transcript |
| `enclosure@url` | The feed's primary media location | The same address will always serve the same audio |
| `podcast:transcript@url` | A publisher-supplied transcript candidate | It is aligned to every version of the audio |

## A link-shaped identifier that should stay put

```xml
<item>
  <title>The Station Clock</title>
  <guid isPermaLink="false">https://old.example/id/48</guid>
  <link>https://show.example/episodes/the-station-clock</link>
  <enclosure url="https://media.example/ep48.mp3" length="4200000" type="audio/mpeg" />
</item>
```

Use the GUID as an opaque string; keep the episode page and media address in their own fields. If the page slug changes, update the stored citation URL without marking the episode new. If the media changes, verify that your transcript still matches the recording, even when the GUID has not changed. [Apple's podcast feed requirements](https://podcasters.apple.com/support/823-podcast-requirements) require stable GUIDs and separate enclosures.

Prefer an authorized publisher transcript when it actually matches the recording. If it is missing, the [TubeText Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript) accepts supported RSS feeds or Apple Podcasts episode URLs; use its documented inputs, not the GUID by itself. For a whole host move, see [matching transcripts across feeds](podcast-host-migration-deduplicate-episodes.md). The XML above is fictional and no media or Actor was run.
