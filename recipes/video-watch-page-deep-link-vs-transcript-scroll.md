# Check whether a transcript link actually seeks the video

A timestamp next to a transcript quote does not make the address a playback link. A link can scroll to the right paragraph while the player still starts at 0:00. Test the address itself, not the fact that you can click a cue inside the already-open player.

## Fictional 38-second demo

| Link on the watch page | What the URL promises in this fixture | Readback |
| --- | --- | --- |
| `/watch/demo#step-export` | Jump to the transcript paragraph | Paragraph visible; player still at 0:00 |
| `/watch/demo?t=18` | Start the same video at 0:18, once the player is ready | First playback begins near 0:18 |
| `/watch/demo` | Ordinary playback | Starts near 0:00 |

The query parameter above is a fictional contract with the site, not a universal player feature. HTML bookmarks and a [media-fragment timestamp](https://www.w3.org/TR/media-frags/) on a supported media URL are different mechanisms.

1. Open the deep link in a fresh signed-out window without saved playback position. Wait for the player to become ready and press play if autoplay is blocked. Check both the player's time and which line or frame appears.
2. Compare against the unparameterized URL and a second nonzero timestamp. If all links start at the same place, check whether a redirect lost the parameter, the player ignored it, or the visible timestamp uses the source video's clock instead of this edited demo's clock.
3. Fix playback before adding Google key-moment markup. On an eligible watch page, [Google's docs](https://developers.google.com/search/docs/appearance/structured-data/video#clip-and-seek-to-action) distinguish authored `Clip` boundaries from the `SeekToAction` URL pattern. Valid markup does not make an ignored URL seek, and does not guarantee search display.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) documents timestamped transcript output for supported YouTube videos. Use the timestamps to locate evidence you are allowed to reuse; they do not validate a separate site's player, watch page, or indexing. TubeText Labs maintains the Actor. Static example only: no video, website, or Actor was run for this recipe.
