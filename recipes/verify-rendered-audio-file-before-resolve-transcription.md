# Verify rendered audio before transcribing a Resolve timeline

A path to a WAV file is not evidence that the export finished. Two [separate](https://github.com/tmoroney/auto-subs/issues/1131) [reports](https://github.com/tmoroney/auto-subs/issues/1132) describe a path without a file and a render stuck at 0%. Treat these as different states, not as one diagnosed bug.

## Check the file you intend to send

1. Record the intended timeline range and audio track or mix. Use a distinct export name so an old WAV cannot stand in for the current render.
2. Wait for the current export to complete. If the job reports incomplete, don't start transcription just because a path appeared.
3. Confirm the exported file exists, is readable and is not empty. Probe the actual file and compare its duration with the chosen timeline range. Use a tolerance appropriate to that export.
4. Listen at two known speech points, including one near the end. A readable WAV with the expected duration does not establish that the correct track, mix or cut was exported.

```bash
ffprobe -v error -show_entries format=duration:stream=codec_type -of json "timeline-export.wav"
```

If the file is absent, troubleshoot the export first. If the range or track is wrong, correct that export rather than retrying transcription. If you already have approved SRT for the same cut, verify its timing against the timeline and import it directly when appropriate. These checks don't fix Resolve or AutoSubs.

The [ffprobe documentation](https://ffmpeg.org/ffprobe.html) covers stream and container inspection. Local tests used synthetic WAV files to distinguish incomplete job, missing file, empty file, wrong duration and ready-to-listen. No Resolve render or transcription provider was run.
