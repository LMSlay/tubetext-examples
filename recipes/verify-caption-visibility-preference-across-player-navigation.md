# Check whether caption visibility survives player navigation

“Captions are off” and “this video has no caption track” are different states. If a player forgets the difference when a video changes, captions can turn back on even though the viewer never asked for them.

## Run the same check across two videos

Use two approved clips with different online caption tracks, and one clip without any. Start with online captions on, switch them off in A, then open B. If the control is documented as a persistent preference, B should stay off even when its track list arrives later. Check same-page video changes, distinct parts of one video and a reopen. If the control is intentionally per-video, verify the UI says so.

| Invented sequence | Expected behavior for a persistent online setting |
| --- | --- |
| A: Off → B loads tracks | Track discovery can succeed without displaying captions. |
| A: Off while an earlier track load is pending | The old reply does not turn captions back on. |
| B: select track 2 → late reply for track 1 | Keep track 2 selected. |
| B: On → clip with no online tracks → open A | The trackless clip shows nothing; it does not silently switch the preference off. |
| Online captions Off, separately enabled local or live captions | Respect those controls independently if the product presents them separately. |

Record the content or part identifier, the track identity, user choice, and the delivered render state. A request tied to the correct video can **still** be stale if it started before the viewer pressed Off or selected another track. Check both the current video and the current choice before applying the reply. When sharing a bug report, use fake clips or report the state transitions without private URLs or caption text.

[KiliKili #863](https://github.com/kakakakacat/KiliKili/issues/863) reports online captions reappearing on the next video. The [pinned track initialization](https://github.com/kakakakacat/KiliKili/blob/9e52ca904913f26fce034ad376170f54859151a4/app-slint/src/player/online_subtitle.rs#L108-L135) selects the first online track after loading the list, and the [callback code](https://github.com/kakakakacat/KiliKili/blob/9e52ca904913f26fce034ad376170f54859151a4/app-slint/src/player/online_subtitle.rs#L146-L175) checks video generation. The same-video delayed reply is a separate test case suggested by that code, not a second observed incident. This is a playback preference check, not a reason to regenerate subtitles.
