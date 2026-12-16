# Check that rejected audio windows advance without unintended re-encoding

Zero subtitle cues tell you what a transcriber emitted, not how many times it processed the audio. Test output and work performed separately before relying on a silence optimization.

1. Use a local fixture that is exactly one analysis window long. Fix the model, sample rate, window size, overlap, and retry settings. If the engine offers a test hook or rejection control, force a no-speech decision in the fixture so the test isolates cursor movement rather than detection quality.
2. Record each encoder entry with its source-audio start and end, the reject decision, and where processing resumes. Compare the trace against the expected window plan. In a one-window run with no overlap or retry, one rejected window should produce no segments and should not schedule another encoder pass over part of the same window. A rising progress percentage isn't proof that the audio cursor moved as intended.
3. Test deliberate overlap and documented retry paths separately. A planned overlap or a counted retry isn't automatically a defect. An unplanned restart inside rejected audio deserves inspection: check whether the resume position was calculated from a timestamp in the discarded decoder output.
4. Test a second fixture with speech, sustained background noise, then speech again. Compare to the known transcript and check a word near each boundary. Verify that silence changes don't leave invented words in the gap or skip legitimate speech after it. Don't promote an experimental resume offset to a universal rule.
5. Keep compute and billing evidence separate. Encoder call counts are diagnostic, not a bill. For a hosted service, compare supported request or charge records if available, and label missing attribution as unknown.

[whisper.cpp issue #4258](https://github.com/ggml-org/whisper.cpp/issues/4258) reports two encoder calls and zero segments in a deliberately rejected single-window test. Its separate noise experiment used modified scoring. This is a static QA guide; it does not independently reproduce either report or establish that any hosted product is affected.

*TubeText*
