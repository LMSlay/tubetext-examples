# Check for an audio track before retrying WebM transcription

A screen recording can play normally and still have no audio stream. If a transcript job reports an audio error, inspect the exact file you submitted before converting it or retrying the request.

```bash
ffprobe -v error -show_entries stream=index,codec_type,codec_name -of json "clip.webm"
```

Read the command's exit status as well as its output. A successful probe that shows a video stream but no audio stream is a different result from an unreadable or incomplete file.

| Probe result | Next action |
| --- | --- |
| Video present, no audio stream | Check the original recording or capture settings for the missing source. Renaming or remuxing the file can't recover audio that wasn't recorded. |
| Audio stream present | Play the same file and listen at a known speech point. A stream can be silent, carry a different source or contain no speech. |
| Several audio streams | Check which track carries the intended speech before exporting or sending it to a transcription service. |
| Probe error | Verify the file is readable and complete before treating the error as evidence of missing audio. |

If the task only needs visual evidence, keep it separate from transcript QA. If an approved caption sidecar exists, use it with its original source/version and label it as existing captions, not a new transcript.

The command was checked locally on two generated one-second WebM files: VP8 video with no audio stream, and the same video with an Opus tone. It distinguished stream presence, not speech. No transcription provider or desktop app was run. The [ffprobe reference](https://ffmpeg.org/ffprobe.html) documents stream inspection.
