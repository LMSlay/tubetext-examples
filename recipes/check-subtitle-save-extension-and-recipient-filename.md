# Check the subtitle filename after saving and before delivery

If the save dialog shows `movie.SRT` but the folder contains `movie.SRT.srt`, the subtitle may still open manually while a recipient looking for `movie.srt` misses it. Inspect the actual exported filename before rerunning transcription.

## Try a two-cue file in an empty folder

Use a disposable copy of an approved subtitle, or this synthetic SRT:

```srt
1
00:00:01,000 --> 00:00:03,000
First test cue.

2
00:00:06,000 --> 00:00:08,000
Second test cue.
```

| Selected filename | What to check after saving |
| --- | --- |
| `movie.SRT` | One matching suffix: preserve the case or explicitly normalize to `movie.srt` if required. Never accept `movie.SRT.srt` as equivalent. |
| `movie` | The chosen SRT format adds `.srt` once. |
| `movie.txt` | Decide which format was intended. Export to a fresh filename in that format; renaming a plain transcript does not add SRT cue timings. |
| `movie.srt` already exists | Save under a distinct name or approve replacement deliberately. If you decline overwrite, verify the existing file did not change. |

Show full file extensions or list the directory; don't rely on the display label in the save dialog. On a case-sensitive destination, `movie.SRT` and `movie.srt` may be distinct files; elsewhere they may collide. [Microsoft documents this distinction, including per-directory case sensitivity](https://learn.microsoft.com/en-us/windows/wsl/case-sensitivity). Check the destination folder, not just your local machine.

Then check two independent things:

1. Open the saved file as text and compare the two cue times and texts. A filename correction should not require generating new cues.
2. For an external subtitle, open the intended video at the destination and verify the expected subtitle is loaded, not an older sidecar. If manual import works but auto-loading doesn't, check that recipient's naming rules. Record the exact filename and whether it was auto-loaded or selected manually.

[pyvideotrans #1564](https://github.com/jianchang512/pyvideotrans/issues/1564) reports duplicate extensions from a mocked save dialog, also affecting a TXT export. The report is not a check of your installed build or your recipient's player. This is a synthetic delivery checklist, not a runtime test or vendor fix. If the approved subtitle already exists, the naming check doesn't require another TubeText run.
