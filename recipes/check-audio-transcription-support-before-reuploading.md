# Check audio transcription support before reuploading

An audio file can appear attached without ever reaching the server. And a successful upload doesn't tell you whether the app can decode that recording or produce the transcript you need.

| Stage | What to check | What not to infer |
| --- | --- | --- |
| Attach | Did the file picker accept it on this device and app version? | A visible preview is not a server receipt. |
| Submit | Did the app confirm receipt or show the job? | A connection error does not prove the file was too large or no job started. |
| Decode and transcribe | Do the current docs support the exact app, model, format and duration? Can it read a valid audio stream? | A file extension, a general upload cap or support on another device doesn't establish this path works. |
| Review | Does the delivered transcript match the recording at the beginning, middle and end? | A summary, a success badge or the first few lines isn't a full transcript. |

[One Codex iOS report](https://github.com/openai/codex/issues/67652) describes a picker rejection and, separately, a paste preview followed by a send error. Neither establishes the cause. The [current OpenAI feature table](https://help.openai.com/en/articles/8555545-uploading-files-audio-and-videos-to-chatgpt) describes uploaded-audio transcription for eligible Work and Codex surfaces and notes that availability can vary. Check the exact surface and model rather than assuming support is universal or unavailable everywhere.

## Try a small, permission-cleared sample first

Use a short test recording whose words you already know. Note the app version, model, file type, size, duration and exact stage that failed. Change one thing at a time. If receipt is unclear, check whether the first job exists before retrying. If the short sample works, it confirms that sample only; it doesn't prove that a longer recording, different codec or another device will work.

Use an existing approved transcript if it meets the need. If the recording must remain local, keep it local. Never make a confidential recording public to get a link.

For a separate hosted workflow, [TubeText Any Video's input schema](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) documents direct media URLs, including M4A. Use it only when the source is already accessible to the service and that processing is authorized. It does not accept another app's attachment preview, unlock its upload support or diagnose the original error. This is a static troubleshooting example, not a live app or provider test.
