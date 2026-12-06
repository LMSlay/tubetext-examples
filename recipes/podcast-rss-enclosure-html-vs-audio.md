# A podcast enclosure says audio/mpeg but returns a web page

I maintain TubeText. The URLs and HTTP results below are fictional. No feed or Actor was changed or run.

A feed can declare `type="audio/mpeg"` for a URL that actually returns an episode's HTML page. That can happen when a feed generator copies the item's page link into `enclosure@url`. Neither a successful HTTP status nor the XML label proves that the body contains audio.

1. In the **exact feed you are importing**, compare the episode's item `link` with its `enclosure` URL. An episode page is appropriate for the former. Look for the publisher's actual media URL in the enclosure of its canonical feed; avoid guessing from a filename or reusing a page link.
2. For authorized public media, follow redirects and check the **final** response. Test a small byte range where supported and confirm you are getting media bytes, not a web page, login screen, or error message. A redirect can be valid; a `200 text/html` response is not proof of playable audio. Don't share private RSS URLs, signed links or auth headers.
3. If you publish the broken feed, correct the generator's enclosure data and validate the resulting feed with a single episode first. Preserve its legitimate GUID if it is the same episode. If the source belongs to someone else, use its supported canonical public feed instead of modifying or repeatedly retrying the broken copy.

| Fictional final response | Decision |
| --- | --- |
| `200 OK` with `Content-Type: text/html` and a player web page | Hold: this enclosure isn't the audio |
| `302` then `206 Partial Content` with verified MP3 bytes | Media confirmed for this check; this doesn't validate the whole file |
| `403` or a sign-in page | Access not verified; don't assume missing audio or try to bypass it |

The [RSS 2.0 specification](https://www.rssboard.org/rss-specification#ltenclosuregtSubelementOfLtitemgt) defines enclosure URL, MIME type, and byte length. [Apple's podcast requirements](https://podcasters.apple.com/support/823-podcast-requirements) call for unique enclosure URLs and support for HEAD and byte-range requests. If the file is actually playable but you are comparing bytes and runtime, see [enclosure size vs duration](podcast-rss-enclosure-bytes-vs-duration.md).

Use a matching publisher transcript if it already exists. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) accepts supported podcast feeds or Apple Podcasts episode links for transcription. It does not repair the publisher's feed.
