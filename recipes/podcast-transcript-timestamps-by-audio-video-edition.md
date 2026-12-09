# Recheck chapter timestamps after replacing a podcast episode with video

A matching episode title does not tell you whether the original chapter times are still correct. Check both the public Spotify player and the RSS enclosure that other apps use before reusing a transcript or chapter file.

## Find which media changed

- **Spotify-hosted show:** Spotify documents opening the existing episode on the Creators website, selecting **Upload new file**, and saving after processing. The replacement video should include the episode audio. Check actual playback after saving; processing and publishing are separate.
- **Externally hosted show:** A direct video upload in Spotify for Creators is available on Spotify’s app and web player. Some hosts also offer direct video distribution to Spotify. Neither path is evidence that the enclosure served to other podcast apps was replaced. Check the host RSS feed separately.

## Verify three points before reusing an old file

Record the episode identifier, the playback surface, the enclosure URL if applicable, and the version or date you checked. Listen for the same start of speech at the opening, around the edit, and near the ending. Note the differences in the direction **new playback time minus old time**.

Synthetic check: the new video adds a ten-second intro and removes a six-second exchange later on.

| Identical spoken cue | RSS audio | Spotify video | Shift |
| --- | --- | --- | --- |
| Host starts first question | 00:45 | 00:55 | +10 s |
| Guest gives the first example | 02:10 | 02:20 | +10 s |
| Host reads the closing URL | 18:00 | 18:04 | +4 s |

Matching first two cues does not make a single +10-second offset safe. Re-time the affected chapters on the video edition and leave verified RSS chapters on the audio edition. If the purpose is to publish a quote link, open the destination and use a timestamp verified in that player. If you cannot identify which edition an export came from, label its timestamps unverified rather than publishing a shared file.

For supported public RSS audio, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is one starting point. This static example did not run an Actor or establish support for fetching a Spotify video directly.

Sources: [Spotify-hosted episode replacement](https://support.spotify.com/gw-en/creators/article/replacing-an-existing-episode-with-video/) · [Externally hosted shows on Spotify](https://support.spotify.com/sz/creators/article/video-episodes-for-shows-not-hosted-with-spotify/).
