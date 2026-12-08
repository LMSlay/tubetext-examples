# Find a podcast transcript when the RSS prefix changes

If an episode suddenly shows “no transcript” after a feed migration, check the XML namespace before sending its audio for transcription. A publisher can use `p2:transcript` instead of `podcast:transcript` without changing the meaning. The prefix is just a label for the namespace.

Match the element's namespace URI and local name (`transcript`) inside the intended episode's `item`. [Namespaces in XML](https://www.w3.org/TR/xml-names/#ns-qualnames) explains why the visible prefix is not the identifier. The [Podcast Namespace spec](https://github.com/Podcastindex-org/podcast-namespace/blob/main/docs/1.0.md) also explicitly recognizes its older GitHub document URI as an alias. Support that named alias rather than accepting any tag called `transcript`.

### Local check with fictional links

```python
import xml.etree.ElementTree as ET

canonical = "https://podcastindex.org/namespace/1.0"
legacy = "https://github.com/Podcastindex-org/podcast-namespace/blob/main/docs/1.0.md"
accepted = {f"{{{ns}}}transcript" for ns in (canonical, legacy)}

feed = """<rss version="2.0"
    xmlns:p2="https://podcastindex.org/namespace/1.0"
    xmlns:old="https://github.com/Podcastindex-org/podcast-namespace/blob/main/docs/1.0.md"
    xmlns:other="https://example.test/other">
  <channel>
    <item>
      <guid>example-1</guid>
      <p2:transcript url="https://example.test/ep.vtt" type="text/vtt"/>
      <old:transcript url="https://example.test/ep.txt" type="text/plain"/>
      <other:transcript url="https://example.test/unrelated.txt" type="text/plain"/>
    </item>
  </channel>
</rss>"""

def transcript_links(xml):
    item = ET.fromstring(xml).find("./channel/item")
    return [el.get("url") for el in item if el.tag in accepted]

expected = ["https://example.test/ep.vtt", "https://example.test/ep.txt"]
assert transcript_links(feed) == expected
assert transcript_links(feed.replace("p2:", "podcast:").replace("xmlns:p2=", "xmlns:podcast=")) == expected
assert transcript_links(feed.replace(canonical, "https://example.test/not-this-namespace")) == expected[1:]
print("PASS: alternate prefixes, documented alias, and wrong-namespace exclusion")
```

The synthetic example returns both documented podcast namespace links before and after the prefix change, and excludes the unrelated tag. No links are requested. In a real export, find the episode by its established ID, preserve all candidate language and format attributes, and verify that the accepted URL actually returns the expected transcript for that episode. A declaration alone doesn't verify that the file loads or matches the audio.

When there isn't a usable publisher transcript and you have permission to process the audio, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) documents RSS and Apple Podcasts inputs for generating text and timecodes. The example above is a separate RSS inventory check, not a claim about the Actor's XML parser. TubeText Labs maintains the Actor; no Actor or real episode was run.
