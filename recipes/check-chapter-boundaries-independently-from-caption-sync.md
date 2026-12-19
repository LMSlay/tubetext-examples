# Check chapter boundaries independently from caption sync

A correctly timed caption file can still produce unhelpful chapter markers. Reuse the verified transcript for the same cut and audio track, then check each derivative against its own acceptance criteria.

| Synthetic observation | Decision |
| --- | --- |
| Captions follow the audio, but the “Setup” chapter starts 18 seconds before setup begins | Correct the chapter marker; keep the approved captions |
| The editor has cut the intro after both files were exported | Recheck both outputs against the new cut, not the old clock |
| Default playback chooses a dubbed track, while the explicit version uses the reviewed original | Verify the selected source and audio path before reporting sync |
| One chapter title misstates the topic; audio and caption words are correct | Edit the title and recheck chapter usefulness without rerunning ASR |

Record media version, chosen audio track, language and original timebase before checking either export. For captions, confirm timing and audible text at several anchors. For chapters, seek each marker and check whether the topic starts there and whether the title helps a viewer navigate to it. Distinguish the source file from the player's default selection.

Store separate acceptance states for captions and chapters. A failed chapter check is not a failed transcription. A different cut or track invalidates any approval that depended on the old version. This is an offline worksheet, not a playback test or a TubeText chapter-generation claim. [AssemblyAI's video editing workflow](https://www.assemblyai.com/blog/top-ways-enhance-ai-video-editing-tools-speech-ai) describes using speech-derived outputs for multiple editing tasks.
