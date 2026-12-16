# Check that live captions use audio time, not arrival time

A recognizer can wait for silence and return a completed line seconds after the words were spoken. The caption's place in the saved recording and the time it became available to a live viewer are two different measurements.

1. Use an authorized fixture with identifiable speech, a long gap, and a second speaker. Mark the speech boundaries on the saved recording. Log source-audio timing and provider completion separately, with an explicit mapping if clocks or units differ. Confirm the offset with the actual recording, not just app logs.
2. Run one case where silence closes a line and one where the provider finalizes a line while the speaker is still talking. Change the silence wait on the fixture and compare the exported cue against the spoken words. Completion latency may change; timing in the recording should still match the corresponding speech. For mid-speech finalization, don't simply use the last frame received for the whole speaker.
3. If the provider receives only selected chunks of audio, its timestamps may omit gaps in the recording. Map each returned audio interval back to the corresponding source interval. Don't concatenate away silence on the playback timeline or apply one offset without checking later segments.
4. Verify both boundaries of multiple cues on the original recording and report live delivery delay separately. If the source-to-provider mapping isn't available, flag timing as unverified; don't stretch, invent, or silently shift approved timecodes.

[Disrecord issue #144](https://github.com/Crit-Fumble/cfg-server-disrecord/issues/144) describes late export cues and a suspected link to the recognizer's completion time. This static checklist does not independently reproduce that report or claim a released fix.

*TubeText*
