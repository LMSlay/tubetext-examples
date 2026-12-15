# Verify DVR closed captions after an offline transcode

If captions work on the server but disappear in an optimized download, verify what was packaged before making new subtitles. A caption service embedded in video is not necessarily listed as a separate subtitle stream. And a track that exists in a package is not necessarily selectable or visible in the player.

## Compare exactly three copies of one recording

Use an authorized test clip with a known caption cue. Keep the episode, source revision and client constant.

1. **Server playback:** Record the selected video version, caption label or service ID, and one expected cue.
2. **Original offline:** Download without optimization if available. Go offline before playing so the client cannot silently use the server track. Inspect the downloaded package with permitted tools and compare the selector and cue.
3. **Optimized offline:** Download the same recording at a lower resolution, such as 720p. Record the actual output version. Inspect embedded caption services as well as subtitle streams and sidecars. Go offline and check selection and rendering again.

| Observation | Next check |
| --- | --- |
| Original offline passes; optimized package has no expected service/track | Inspect the transcode and package configuration before blaming the player. |
| Expected captions are in the package but missing in the selector | Check offline track discovery and client support. |
| Track can be selected but no cue appears | Compare decoder support and cue timing with the source. |
| Package cannot be inspected | Report “not visible offline”; do not claim the track was stripped. |
| Original and optimized versions both fail offline | Investigate the shared offline path before attributing it to the resolution change. |

Preserve the reviewed source captions. If you need a sidecar for the offline copy, use an authorized source and verify its timing against that exact version. Don't assume that captions visible during online playback were saved locally.

[Rivulet #969](https://github.com/l984-451/Rivulet/issues/969) includes a user report that original 1080p playback after download offered closed captions, while the 720p optimized download of the same recording did not. This does not prove whether the package or offline selector was responsible. This is a static TubeText checklist, not a reproduction, product compatibility claim, or proof a fix shipped.
