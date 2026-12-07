# Tell a blank podcast feed response from a feed with no episodes

An empty response body is not an empty episode catalog. In a scheduled podcast ingest, validate the feed before it can replace the last known episode list or trigger another transcription batch.

## Four responses, four outcomes

| Fictional HTTP response | What it means for the importer |
| --- | --- |
| `200 OK`, zero bytes | No usable feed document. Keep existing episodes and record a fetch/validation failure. |
| `200 OK`, HTML sign-in or error page | A document arrived, but it is not the expected public RSS. Check the final URL and stop; do not ingest the HTML as a feed. |
| `200 OK`, valid RSS channel with no `item`s | That response contained zero episodes. Record an empty snapshot, not proof the entire archive was deleted. |
| `304 Not Modified` after a conditional request | Reuse the matching cached feed; an empty response body is expected. Without that cache entry, fetch again without the validator instead of creating an empty result. |

[RSS 2.0](https://www.rssboard.org/rss-specification) allows a channel to contain any number of items. [HTTP 304](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.4.5) is a conditional-request response, not a new feed delivered with no episodes.

## Test with an episode already in your cache

Suppose your last good snapshot contains three items. On a transient blank reply, preserve all three and use a bounded retry with a delay. On a matching 304, reuse the same three without generating anything new. On a valid zero-item response, mark that snapshot empty without deleting stored transcripts. If the feed suddenly goes from three items to zero, verify the identity and a later observed snapshot before treating any item as withdrawn.

Once the source is valid, shortlist authorized public audio by episode ID before transcription. The [TubeText Podcast Transcript input](https://apify.com/tubetext/podcast-transcript/input-schema) accepts podcast RSS and has a maximum-episodes option. That option limits selection, not the feed's publishing history, and says nothing about your own HTTP cache behavior. Check [current charges](https://apify.com/tubetext/podcast-transcript/pricing) before generating. The table is a static fixture, not a live feed or Actor test.
