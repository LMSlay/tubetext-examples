# Verify meeting transcript restart ignores stale callbacks

Test with a synthetic or explicitly authorized meeting. Turning capture off must stop recording and transcription for the disabled interval. It is not just a toggle that hides results.

1. Keep the same test room, meeting identity, participants, and provider across the run. Start authorized capture and speak a unique phrase. Confirm that it is saved once. Record the capture instance separately from the meeting ID.
2. Turn capture off, confirm the disabled state, and use a second marker that must not be captured or transcribed. Check both the persisted notes and the capture/provider state. Do not buffer disabled speech for import when capture resumes.
3. Restore capture only after the required authorization and indicators are in place. Speak a third marker. Confirm that previously saved notes remain and only authorized new speech is appended once.
4. In a local fixture, deliver delayed speech and stop callbacks from the first capture after the new capture starts. Neither should change the resumed transcript or stop its capture. A valid stop from the current instance should still work. Repeat a current speech callback and confirm it doesn't duplicate a saved segment.
5. Check the final export and state logs in order: original marker present once, disabled marker absent, resumed marker present once, late callbacks ignored, and final enabled/disabled state as expected. No provider switch is needed for this test.

[OpenClaw #224111](https://github.com/openclaw/openclaw/issues/224111) proposes regression coverage for this lifecycle transition with the same provider and occupied room. It does not report a confirmed production failure. This is a static QA checklist, not a test of a live meeting or hosted service.

*TubeText*
