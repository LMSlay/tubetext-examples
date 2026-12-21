# Keep Instagram Reels with reused audio as separate transcript records

A group of Reels can use the same sound without saying the same thing. [Instagram explains original audio reuse](https://srt.facebook.com/help/instagram/329208821595430/) and lets creators [mix audio they record with another soundtrack](https://srt.facebook.com/help/instagram/230281678718547/?cms_platform=android-app). Use the audio credit for browsing a trend, not as proof that two clips carry the same voiceover, product claim or on-screen message.

| Evidence | Keep it as | Do not treat it as |
| --- | --- | --- |
| Reel link or shortcode | One creative record, with a capture date | Every other video using the sound |
| Audio credit shown in the player | An optional grouping label | A verified speaker, a speech transcript, or proof of usage rights |
| Words audible in the chosen Reel | The checked recording's speech with a time range | The speech in another Reel or in a previous playback |
| Captions, on-screen text or lyrics | Separate text with its source | A replacement for missing speech |

For example, two fictional Reels use the same beat. One says “free delivery”; the other has only a visual product comparison. Keep both rows. If a transcript is empty, distinguish “heard no speech” from “audio unavailable for verification.” If an old and new observation of one Reel differ, keep both capture dates. [Instagram describes circumstances where sound can be muted and a muted audio track can be replaced](https://srt.facebook.com/help/instagram/825171856327681/). Missing speech alone does not establish why the audio changed or whether the original recording can be recovered.

[TubeText's Reels transcript output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema) lists separate fields for the Reel shortcode, transcript and other text. It does not document a soundtrack ID or mix history. In an existing export, join or deduplicate by verified Reel identity for a clip-level review; use the audio grouping only when sourced separately. This is a documentation example, not a live analysis or rights check.
