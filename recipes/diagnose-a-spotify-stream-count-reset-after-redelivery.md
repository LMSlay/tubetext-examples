# Diagnose an apparent Spotify play-count reset after redelivery

When a single is re-delivered on an album and the new page seems to start from zero, first check whether you're comparing the same recording, whether the displayed count is actually zero, and whether the delivery has had time to settle. This is a short evidence packet for the distributor, not a way to force Spotify to link tracks.

1. **Save both exact track links.** Write down the original single URL and the album track URL, with the release names and the time you checked them. Compare their visible track counts in the same Spotify desktop context. A blank, hidden count or “less than 1,000” is not an exact zero.
2. **Verify the supplied files and metadata.** If you control the release, compare the delivered audio and metadata, not just the release title. Include duration, track title, artist name and the ISRC from your release records. The same ISRC with a notably different duration is a mismatch to investigate, not proof the two files are identical.
3. **Check again before calling it permanent.** Keep the first observation and one subsequent comparison. If a link resolves to another track in a market, preserve the requested and observed links instead of replacing one in your notes. A simultaneous snapshot can identify an apparent mismatch; it does not show when or why it started.
4. **Escalate only the remaining discrepancy.** Give your distributor the two links, observation times, durations, exact missing or discrepant count label, and the authorized delivery IDs if available. Don't include passwords, unrelated royalties, or private credentials. Leave the old release untouched until there is a verified disposition; a public count doesn't establish the status of royalty accounting.

| Synthetic case | Next check |
| --- | --- |
| Same ISRC, single duration 3:25, album duration 2:16 | Compare the delivered audio versions before assuming linking |
| New page initially has no visible count and both counts agree later | Mark the first observation as temporarily unresolved, not a confirmed loss |
| The same verified recording contributes to both release totals | Do not add the single and album totals as independent streams |
| New link still differs after repeat observations and matching metadata | Send the evidence packet to the authorized distributor; cause remains unknown |

[Spotify's redelivery advice](https://support.spotify.com/us/artists/article/re-uploading-music/) explains that track-linking relies on matching audio and metadata and recommends checking the desktop count. [Spotify's counting rules](https://support.spotify.com/us/artists/article/how-your-streams-are-counted/) say one song can contribute to multiple releases. [UnitedMasters' migration guide](https://support.unitedmasters.com/hc/en-us/articles/45419539066131-Catalog-Migration-Platform-Specific-Tips-Tricks) gives distributor-side checks.

[TubeText Spotify Play Count](https://apify.com/tubetext/spotify-play-count-scraper/output-schema) documents a nullable track play count. It can be considered for collecting comparisons, not for verifying the delivered master, obtaining distributor ISRCs, repairing links or reconciling royalties. This is a static guide; no live run was used.
