# Verify two selectable subtitle tracks on a TV player

A file can contain the correct original captions and a correct translation and still show only one on a TV. Check track selection separately from the subtitles themselves. [Hopper #302](https://github.com/wjbeckett/hopper-webos/issues/302) describes that distinction for Android TV.

## Run four checks on the exact delivery cut

| Selection | Expected playback |
| --- | --- |
| Both off | Neither subtitle appears. If text remains, check for burn-in before blaming either soft track. |
| Original only | Original text appears with the right label, timing and language. |
| Translation only | The approved translation appears independently with its own label and timing. |
| Both on | The two different tracks appear together when their times overlap, without covering each other. |

For a synthetic overlap check, give the original cue 10.0–12.0 seconds and the translation 10.5–12.5 seconds. Check a frame before overlap, one during overlap and one after it. That distinguishes two separately timed tracks from a duplicated track or a permanent overlay. Use intentionally different text so selecting the same track twice can't pass.

If the player's settings offer only one track at a time, record that capability limit. An image-based subtitle stream is not a text sidecar, even if both look alike during playback. Verify format and actual device support before requiring a text-only secondary renderer. If one overlay hides the other, adjust the destination player or document the limit; new transcription won't fix the layout.

[Android Media3's track-selection guide](https://developer.android.com/media/media3/exoplayer/track-selection) distinguishes groups and track overrides. Track presence and language preference do not by themselves establish simultaneous rendering. An existing [TubeText SRT export](https://apify.com/tubetext/youtube-transcript-fast/input-schema) can serve as the original-language input, but needs a separately approved translation for this test. No TV app, device or Actor was run for this guide.
