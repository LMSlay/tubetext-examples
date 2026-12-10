# When a podcast is missing from Overcast search, check its RSS separately

A public podcast can be playable from a feed URL even if its name doesn't show up in Overcast search. Check the directory, the feed, and the episode separately before diagnosing a missing show or buying another transcript.

[Overcast's publisher documentation](https://overcast.fm/podcasterinfo) says it uses the Apple Podcasts directory to determine eligibility for search and recommendations. A listener can also open **Add Podcast → Add URL** and enter a public RSS feed directly. Adding it as a listener is not a directory submission.

| Observation | What you can conclude |
|---|---|
| Correct Apple listing; no Overcast search result | Overcast discovery is not confirmed. Check the exact Apple show identity and its timing rather than changing the feed. |
| Public RSS URL loads, and the target episode plays after adding it | The direct-feed path works for that episode; it does not prove search visibility. |
| Show plays, but the RSS item doesn't provide a transcript link | Audio access is verified, not transcript availability from that item. |
| Episode on Apple doesn't match the one in RSS | Compare episode GUID, publication date and enclosure before matching files or timestamps. |

For a synthetic check, suppose a show called *Field Notes* appears under two different publishers. The correct publisher's public feed opens the episode you need, but Overcast search only returns the other show. Record `direct feed verified` and `search placement unverified` for the intended publisher. Don't attach the other show's transcript or treat the feed access as a listener count. Never publish a private subscriber feed URL.
