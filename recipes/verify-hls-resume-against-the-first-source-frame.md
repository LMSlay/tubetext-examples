# Check HLS resume against the first source frame shown

A seek target tells you where playback was requested. It does not necessarily tell you where the new HLS session actually begins. If copied video starts at an earlier keyframe but captions use the requested position as session zero, subtitles and saved progress can disagree with the picture.

1. Choose an approved source with a visible timestamp or identifiable frames, known caption transitions, and two audio tracks. Keep the source subtitle unchanged. Record the requested seek time, session identifier, first displayed frame in source time, and the player's position at that frame. A first packet timestamp is not necessarily the first visible frame; use a source frame match or confirm the timestamp mapping.
2. Start at zero as a control. Then resume at a known keyframe and between keyframes, and switch audio tracks mid-file. Repeat with copied video and a re-encoded control if your delivery path supports both. Measure the first shown source frame in each new session; don't assume the offset from a prior session still applies.
3. Match captions by source time, not by where you clicked. If the request was 780.293 s but the first visible frame is at 778.861 s, the difference is 1.432 s. If that frame appears at session time zero, a source cue at 781.200 s should appear about 2.339 s into the session, not 0.907 s. If the player discards earlier frames or preserves a nonzero session clock, measure that mapping before calculating the cue time.
4. Compare the displayed cue, on-screen progress and saved resume position to the same source frames. Check immediately after the session starts and again later to distinguish a fixed offset from drift. Set your tolerance before viewing the results based on the output frame cadence and timecode precision.
5. If the difference changes from one resume to the next, check the session-to-source time mapping before editing the SRT. A global subtitle shift can fix one session and break both the next session and playback from the beginning.

[Bolognesa issue #251](https://github.com/avillen/bolognesa/issues/251) reports that pattern in converted HLS sessions and proposes a keyframe explanation. This static checklist does not independently validate that diagnosis or claim any player was tested.

*TubeText*
