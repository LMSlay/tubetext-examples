# Check transcript names before delivering a batch

Two recordings can share a filename without being the same recording. If an exporter flattens directory paths, `speaker-a/clip.wav` and `speaker-b/clip.wav` can both target `clip.txt`. The batch can appear successful while one transcript is missing.

[WhisperX #1531](https://github.com/m-bain/whisperX/issues/1531) reports this for a direct TXT writer test, not a full speech-recognition run. This synthetic manifest check is not a test of that exporter or a vendor fix.

| Source ID | Input | Expected text marker | Distinct delivery filename |
| --- | --- | --- | --- |
| A01 | `speaker-a/clip.wav` | First interview opening. | `A01-clip.txt` |
| B01 | `speaker-b/clip.wav` | Second interview opening. | `B01-clip.txt` |

1. Before writing, map each authorized input to its output location and format. See how the destination treats letter case: if it treats `Clip.txt` and `clip.txt` as the same, a case-only difference is not a distinct name. For a second check, put an existing file at a planned destination and decline replacement; verify it stays unchanged.
2. For two successful inputs expect two separately named transcript records or files, according to the delivery format. Compare source IDs and expected text, not just the number of files. In `all`-format delivery compare each requested format *per source*: two files could be TXT and SRT from only one recording.
3. If a destination collided, look for an authorized intermediate transcript or previous artifact version. Remap or export by source ID before paying to transcribe again. If the original result can't be recovered, mark the affected source missing rather than reporting the batch as complete.

A remote TubeText result can be a source for transcript text and timing. The downstream naming policy and delivered files still need separate verification. No live calls or destination writes were performed for this example.
