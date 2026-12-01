# Set the caption language in a YouTube embed without mistaking it for an export

If you need French captions to open by default on an embedded lesson, configure the player. If you need editable French words and timestamps for an LMS handout, obtain a separate caption file. The player URL doesn't provide one.

## Pick the setting for the job

| Goal | Check |
| --- | --- |
| Translate the player's buttons and tooltips | Set `hl` for the interface. YouTube may still choose captions based on viewer preferences and available tracks. |
| Prefer French when captions are turned on | Set `cc_lang_pref=fr`. |
| Show the preferred captions when the player loads | Add `cc_load_policy=1`. Check that the right track is available on that exact video. |
| Archive or edit the caption cues | Save a separate timed file from an authorized source. YouTube's Data API lists track metadata separately from downloading the cue text. |

## A quick A/B check

Replace `VIDEO_ID` with your own video ID. Try both URLs in a clean browser profile on the page where you actually embed them.

```text
https://www.youtube.com/embed/VIDEO_ID?hl=fr
https://www.youtube.com/embed/VIDEO_ID?hl=fr&cc_lang_pref=fr&cc_load_policy=1
```

Check the interface, whether captions start on, and which language the player shows. Repeat for one video that has only an English track. French controls, a selected language preference, or translated captions visible to a viewer are not proof of a separately published French track that you can export. Inspect the exact video and distinguish the original track from a translation.

For an independent reading copy, first use the original caption file or an authorized Studio export if available. If you already use [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast/input-schema) for material you're authorized to process, its input schema documents `includeSrt`. Check the actual returned language and compare at least the first and last cue against the video. An ASR transcript is a new transcription, not the publisher's original track or an automatic French translation.

This is a configuration example with a placeholder video ID. No player test or Actor run was performed for this guide.

Sources: [YouTube embedded player parameters](https://developers.google.com/youtube/player_parameters#cc_lang_pref), [caption track listing](https://developers.google.com/youtube/data/reference/rest/v3/captions/list), [TubeText input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema).
