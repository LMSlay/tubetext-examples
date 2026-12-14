# Verify playback and meeting time after a recording gap

A subtitle can point to the right word in the delivered audio and still report the wrong time of day. After a laptop sleeps or a recorder restarts, the file may join captured audio from before and after the gap. The meeting clock doesn’t skip with it.

[Smart Meeting issue #1](https://github.com/graffkevin/smart-meeting/issues/1) reports that a Mac resumed microphone recording after sleeping, while the system-audio track reportedly did not resume. This is a reported case, not a reproduction or a conclusion about every Mac recorder.

## Keep two clocks

| What you need | What to use |
| --- | --- |
| A clickable cue in the exported recording | The **delivered file’s playback offset**. [WebVTT](https://www.w3.org/TR/webvtt/) uses cues on a media timeline. Check cues against the exact file and track in the recipient’s player. |
| When the words were spoken in the meeting | A separately verified **wall-clock time** tied to the exact captured span and track, with time zone. Derive it only where independently checked anchors support the mapping. |

**Invented example:** A meeting starts at 09:00. The mic records until 09:08, then resumes at 09:37. The delivered file joins the two spans with no inserted gap. A quote one minute into the resumed span belongs at **00:09:00 in the file** and **09:38 on the meeting clock**, if the resumed span is verified. Adding 29 minutes to the whole subtitle file would move the earlier cues out of sync. Do not use the microphone’s restart point as evidence that a different audio track resumed.

## Before delivery

1. Inventory the actual rendition and the separate tracks. Confirm speech just before the interruption and again in each track after it; silence, track absence, and verified missing capture are different outcomes.
2. Seek to a known phrase on both sides of every seam in the delivered player. Keep editor and playback offsets distinct if the file was trimmed or padded. For meeting-time citations, verify anchors on each continuous span; don't interpolate through an unrecorded interval. If verification fails, label the meeting time unknown, even when the playback cue works.
3. If part of a track wasn't captured, flag the missing source. Don’t rerun speech recognition expecting it to recover audio that isn’t present. If an authorized alternate recording exists, match it to the exact segment before using it.
4. Keep gap annotations separate from spoken captions. A transcript or a caption file does not establish that no one spoke during a missing interval.

This is a static TubeText example. No recording, playback, or transcription service was run.
