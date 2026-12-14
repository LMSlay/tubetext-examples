# Verify the audio track before transcribing a screen recording

A screen recording can show the full workflow without having an audio stream. In that case a transcript is not applicable, but the visual task can still be possible. A failed probe, an unreadable audio stream, and a quiet recording are different cases.

A user in [Codex issue #67887](https://github.com/openai/codex/issues/67887) reported getting repeated transcript-stage errors while asking about on-screen behavior in a video-only WebM. This is a reported symptom, not a confirmed cause or an application test.

## Check the exact file you will use

For an authorized local file, inspect the complete stream inventory. [FFprobe](https://ffmpeg.org/ffprobe.html) can report stream types:

```sh
ffprobe -v error -show_entries stream=index,codec_type,codec_name -of json ./screen-recording.webm
```

Check the command exit status as well as the output. Don't infer absence from a partial response, a bad file path or a failed read. If audio exists, select the intended track and check that it decodes. Hearing nothing in a short sample doesn't establish that the whole recording lacks speech.

- **No audio stream, verified:** mark transcription not applicable. Don't issue repeated paid transcription jobs or present an empty transcript as success.
- **Inventory incomplete or audio undecodable:** report which check failed. Use an authorized, readable copy if one exists; don't label it silent.
- **Audio present and decodable:** verify whether it has relevant speech; process only the approved track and the needed span.
- **On-screen question:** verify that the tool actually received decoded frames from the same recording at the relevant times. A filename, duration, or transcript does not prove access to visual content. If frames are unavailable, say so rather than guessing what was on screen.

For example, a video with only a video stream may still show a menu at 00:13. Report that observation only if you saw it in the right version. Leave the soundtrack undescribed. If speech is required for the task, ask for the authorized original with audio or a separate matching track.

Static TubeText example. No file was opened, no media was uploaded, and no provider was called.
