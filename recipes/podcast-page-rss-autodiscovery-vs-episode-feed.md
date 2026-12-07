# A podcast webpage's feed link is a candidate, not an episode source

A show's webpage can advertise several feeds: a site blog, a trailer feed, and the full podcast. A guessed `/feed.xml`, the first XML-looking link, and the URL of the HTML page are not interchangeable inputs.

The [HTML Standard](https://html.spec.whatwg.org/multipage/links.html#link-type-alternate) describes feed autodiscovery via `link rel="alternate"` with type `application/rss+xml` or `application/atom+xml`. The first matching link is the default feed for that HTML document, not proof it contains the podcast audio you want. [Apple's podcast feed requirements](https://podcasters.apple.com/support/823-podcast-requirements) call for episode GUIDs and media enclosures.

## Fictional check

One publisher page lists these relative links. Resolve them against the effective document base URL and check their contents before selecting an input.

| Candidate | What the feed actually contains | Decision for the episode “Field Notes 12” |
| --- | --- | --- |
| `/blog/feed.xml` | Valid Atom posts, no target episode or audio | A real feed, not this podcast |
| `/trailers/rss.xml` | Podcast RSS with only the series trailer | Wrong catalog for this episode |
| `/shows/field-notes/feed.xml` | The expected show and target item, with episode GUID and an audio enclosure | Candidate; confirm matching episode and usable public media |

If the HTML has no tags, look for a publisher-provided RSS link rather than concluding the show has no feed. Check the final response, show and episode, and media before a batch. Keep the HTML source URL, verified RSS URL and episode identity in different fields. Don't use private subscriber feed URLs without authorization or share URLs that embed access tokens.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) takes podcast RSS and Apple Podcasts links. HTML feed discovery is a separate preflight, not a feature assumed for arbitrary publisher pages. The table is synthetic; no media was fetched and no Actor ran.
