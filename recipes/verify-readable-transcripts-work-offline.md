# Check that a readable transcript works offline

A video that plays offline does not guarantee offline access to its transcript. Subtitles over a moving video are also not a substitute for a searchable document. Deliver and test the two separately.

1. Start with a video and transcript you are allowed to save and distribute to the intended learners. If the service permits offline viewing but provides no authorized export, use a transcript supplied or approved by the creator instead, or mark the offline transcript unavailable. Do not treat a playback entitlement as permission to extract or redistribute media.
2. Save a readable local TXT or self-contained HTML file. Include the lesson title, version, language and timing status. Add plain timestamps only if you have verified timed source cues. Optionally provide a separate SRT/VTT for use with an authorized player and media file; label that separately from the transcript.
3. On the learner's intended device, close the transcript and app, disable Wi-Fi/cellular, then reopen the actual local document from its folder. Search for a known phrase near the beginning, middle and end. Check text selection, readability at larger size, and whether any HTML styling or search depends on a remote script. An already-open browser tab is not a cold offline test.
4. If timestamps are part of the delivery, seek to those times in the matching authorized offline video and compare what is said. If time markers open an online site, check them instead as manual seek points or label them online-only. Untimed text can pass the reading/search requirement without passing synchronization.

| Observation | Report |
| --- | --- |
| Video plays; the transcript is a web link that fails offline | Offline transcript missing. |
| Local text opens and searches, but has no verified timestamps | Offline text passes; synchronization not provided. |
| Text searches and sampled timestamps match the exact lesson | Offline reading and sampled timing pass. |
| Only an SRT opens in the video player | Captions available; standalone transcript not verified. |

[MorpheApp #6553](https://github.com/MorpheApp/morphe-patches/issues/6553) requests a readable transcript for offline study, explicitly separate from subtitles. This static checklist does not show that the app exports media or transcripts, and does not describe bypassing its download restrictions.
