# Keep plain captions when speaker assignment fails

A subtitle file with words and timestamps can be usable even when the optional speaker pass failed. Don't overwrite that file with a speaker-labeled version that only adds `[None]`.

## Check the stage that assigned labels

1. Save the verified plain SRT separately. Keep its text, time ranges, and source audio revision.
2. Read the output of the **current speaker assignment for that audio**, not just the existing word-timestamp file. Check that the assignment contains labels accepted by the tool's output schema. Numeric label `0` can be valid: don't use a generic truthiness check.
3. Publish speaker-formatted captions separately only after checking label coverage and listening to a representative speaker transition. If no labels were returned, deliver the plain SRT and report “speaker attribution unavailable.” If labels cover only part of the file, call it partial rather than inventing names for the gaps.

Try three small static fixtures using the same two valid timed words:

| Speaker fields on the two words | Expected handling |
| --- | --- |
| Both missing | Keep plain SRT; no speaker output |
| Both valid, including a numeric zero in a schema that permits it | Inspect assignments and timing before publishing labeled output |
| One valid, one missing | Keep plain SRT; mark speaker attribution partial |

An existing word-timestamp file is not proof that the speaker pass wrote anything. In [pyvideotrans #1572](https://github.com/jianchang512/pyvideotrans/issues/1572), the reporter saw a failed diarization pass followed by a rewrite that prefixed captions with `[None]`. In the cited revision, the [resegmentation gate](https://github.com/jianchang512/pyvideotrans/blob/510aaa28/videotrans/task/_stage_diariz.py#L16-L30) checks for a word-timestamp file, while the [formatter](https://github.com/jianchang512/pyvideotrans/blob/510aaa28/videotrans/process/_stt_utils.py#L487-L595) can convert a missing label to a string. The code-path check does not reproduce the complete app or establish a fix. Avoid deleting every occurrence of the string in finished text; handle missing labels as metadata before building a prefix.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) offers optional estimated speaker labels on supported inputs. These are not a substitute for listening to the audio when speaker identity or overlap matters.
