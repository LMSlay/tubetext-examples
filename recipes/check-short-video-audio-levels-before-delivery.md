# Check short-video audio levels before delivery

A short-form edit can have readable captions and a clear visual hook while its dialogue is too quiet or its final encode contains peaks. Evaluate the exported file separately from the transcript, creative breakdown, and editor preview.

## Keep the measurements attached to the right version

1. Identify the authorized edit, exact export revision, selected audio track, intended delivery player, and duration. An earlier cut, a different language track, or a muted preview is not the final export.
2. For the export, use a loudness meter implementing the applicable measurement standard. Record integrated loudness (LUFS) and maximum true peak (dBTP) separately, with meter/settings and track identity. A sample-peak meter is not sufficient evidence of true peak. Store the actual values; missing measurements are unknown.
3. Compare with the agreed delivery specification, if one exists. A broadcaster's target does not automatically apply to a social-video platform. Treat the example limits below as a fictional client's specification, not a platform recommendation.
4. Listen to the actual export, including the opening, a quiet spoken passage, a loud transition and the closing words. Check intelligibility, unexpected level changes and clipping artifacts. Integrated loudness within range does not guarantee clear speech. Use a consistent listening setup, and do not infer a meter value from a subjective impression.
5. If a target-device playback check is required, review the actual delivered rendition on that device. A local export passing does not prove the platform rendition passed. Recheck every required gate after changing the export.

## Fictional acceptance sheet

For this example only, the agreed range is -19 through -17 LUFS inclusive, maximum true peak -1 dBTP, and all four listening segments must be clear. The final target-device playback check is required. These numbers are invented for the example, not measured audio or a recommendation for YouTube, TikTok or another service.

| Final export | Integrated LUFS | Maximum true peak dBTP | Listening | Target-device check | Decision |
|---|---:|---:|---|---|---|
| A | -18 | -1.5 | All four clear | Passed | PASS |
| B | -18 | -0.4 | All four clear | Passed | FAIL: peak outside spec |
| C | -18 | -1.5 | Quiet speech unclear | Passed | FAIL: speech |
| D | -18 | unknown | All four clear | Passed | UNKNOWN: peak not established |
| E | -18 | -1.5 | Opening clear, other passages not reviewed | Passed | UNKNOWN: listening incomplete |
| F | -18 | -1.5 | All four clear | Not performed | UNKNOWN: rendition not established |
| G | -18 | -1.5 | All four clear | Passed | UNKNOWN if evidence belongs to prior revision |

A known failure prevents release; do not convert missing or mismatched evidence to PASS. For a comparison between two differently cut clips, retain separate measurements and duration rather than attributing the entire loudness difference to new processing.

## Where structured video analysis fits

[TubeText Video Breakdown AI output](https://apify.com/tubetext/video-breakdown-ai/output-schema) documents opening-hook, shot and spoken-content fields. Those fields can help prioritize passages for review. They are creative-analysis observations, not an audio meter reading, a listener comprehension study or actual audience retention. Keep measurement and human playback results in a separate acceptance sheet. Do not treat missing audio data as silence.

Use [EBU's loudness guidance](https://tech.ebu.ch/loudness) for the concept of loudness measurement and [EBU Tech 3343](https://tech.ebu.ch/docs/tech/tech3343.pdf) for the distinction between sample peak and true peak. Use the specification actually agreed for your destination. For visual caption and crop checks, use the [separate vertical-reframing checklist](verify-burned-in-captions-before-vertical-reframing.md).

Static worked example only. No audio, actual export, player, loudness meter, platform transcode or Actor run was tested.
