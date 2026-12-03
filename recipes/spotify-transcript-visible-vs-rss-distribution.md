# A transcript visible in Spotify may not be in your public podcast feed

If a corrected transcript appears in Spotify but not in a second player, check distribution before retranscribing. [Spotify for Creators](https://support.spotify.com/us/creators/article/managing-episode-transcripts-on-spotify/) documents separate controls for showing transcripts on Spotify and distributing them to other platforms via RSS. Transcript tools are not available to all creators; host and player support also matter.

| What you checked | What it establishes |
| --- | --- |
| Correct wording in Spotify playback | The tested Spotify episode shows the corrected text. |
| A transcript link in the public RSS item | The item advertises a file. Open the linked file to see whether it carries that correction. |
| Correct wording in another player | That player presented it for this tested episode; other players may behave differently. |

**Fictional example:** You corrected “Lina” to “Leena” in a local VTT. Spotify now displays “Leena,” but the public feed points to a VTT still saying “Lina.” That's a version or distribution problem. Generating a third transcript won't update the public link by itself.

1. Keep the corrected timed file locally. Spotify documents a 5 MB upload limit and accepts VTT or SRT with timestamps for playback sync. It also warns that turning automatic transcripts back on can replace an uploaded transcript.
2. For a show you control, check the separate RSS distribution setting if offered. If you use another host, inspect the public feed it actually serves; don't assume Spotify changes the external host's feed.
3. Find the exact episode's [transcript link](https://podcasting2.org/docs/podcast-namespace/tags/transcript), open it signed out, and compare a recognizable sentence and nearby timestamp. If the feed already points to the correct accessible file, check the [target player's selection](podcast-rss-transcript-language-selection.md) and refresh behavior before changing the content again.

This example is static. No Spotify account, podcast feed, or Actor was accessed.