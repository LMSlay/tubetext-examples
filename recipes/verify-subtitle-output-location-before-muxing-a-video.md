# Verify the subtitle file actually used when muxing a video

A subtitle export can succeed while the packaging step reads a different file or includes no subtitle track. If the correct subtitle file already exists, check the handoff before regenerating it.

1. **Record what the producer wrote.** Keep the approved export intact. Note the exact video cut, language, subtitle role, approved revision, and resolved file location. Where supported, record a checksum or compare authorized cue samples so that two files with the same name can be distinguished.
2. **Record what the muxer actually consumed.** Look at the input mapping or packaging log from the same run. A file beside the video, an output-folder path, and a basename shown in a UI can refer to different artifacts. Match the resolved input to the approved revision, not simply to the newest or first same-name file. If the consumer's source cannot be established, hold the release rather than guessing.
3. **Inspect the packaged copy.** A successful process exit does not prove a subtitle stream was selected. Check the subtitle tracks, language and intended role in the exact final file, then select the expected track in the destination player. Check distinctive early and late cues against the same approved cut. A player that finds an external sidecar does not prove the copy contains an embedded track.
4. **Fix the handoff, not the text, if the text is already correct.** Point the authorized packaging workflow at the confirmed export and verify a separate new output. Keep known-good files and don't overwrite a prior deliverable during investigation. If the target format cannot represent the approved styling or track, agree on the intended delivery format before replacing it.

| Observation | Next check |
| --- | --- |
| Approved sidecar exists but the consumer looks beside source | Resolve and compare input paths and revisions |
| Same name, different verified version | Use the approved artifact only |
| Mux succeeded, expected track absent | Verify stream selection |
| Player shows subtitles with a local sidecar present | Verify the final container independent of the sidecar |

[DubTitlerr issue #105](https://github.com/XenaRathon/DubTitlerr/issues/105) reports a writer and mux input searching different locations. The [FFmpeg stream-selection documentation](https://ffmpeg.org/ffmpeg.html#Stream-selection) explains how output stream selection differs from simply providing an input. This checklist does not reproduce that bug or claim a TubeText muxing capability.
