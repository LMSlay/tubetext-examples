# Match unlabeled local MKV audio tracks before transcribing

If a player calls every audio track “Audio,” do not assume they've lost their metadata, or pick the first track in that language. The container, player menu, and actual dialogue are three different checks.

1. **Inventory the exact file.** For a recording you have permission to process, list audio streams and their tags without exporting anything:
   ```sh
   ffprobe -v error -select_streams a -show_entries stream=index,codec_name:stream_tags=language,title -of json ./recording.mkv
   ```
   The displayed indices are for this input file. Record the file revision along with the selected stream index; recheck after a remux or export. A default flag or an English tag doesn't mean “main dialogue.”
2. **Separate a menu problem from a track problem.** If the file has names but the player menu does not, use the source-side inventory and compare it with what plays. Another input such as HLS showing labels is not evidence about the MKV. If tags are absent or contradictory, don't infer content from the playback order.
3. **Listen to a short dialogue segment from the intended stream.** Distinguish the main mix, alternative dub, commentary, and descriptive narration, even if their language tags match. If it's ambiguous, inspect a second point or ask the owner before using a paid transcription job.
4. **Send one verified audio track to a workflow that accepts it.** If the workflow can't explicitly select a stream, prepare an audio-only copy of the verified track using an appropriate export tool, and check its opening dialogue and timing origin. Keep the original file and record the selection alongside any transcript. This procedure does not imply that a TubeText Actor accepts local MKV files or offers a stream selector.

| Synthetic inventory or playback result | Decision |
| --- | --- |
| Stream 2 `eng` “Main” and stream 3 `eng` “Commentary”; both appear as Audio | Listen and select the main dialogue stream, not just `eng`. |
| The menu shows names for an HLS source | No conclusion about names or selection for your local file. |
| A replacement export places stream 3 first | Re-inventory and listen again rather than reusing the old index. |
| The selected stream is still ambiguous | Pause transcription before incurring another job cost. |

See the [ffprobe manual](https://ffmpeg.org/ffprobe.html) and the [Matroska element reference](https://www.matroska.org/technical/elements.html) for track names and languages. The examples are synthetic. The command is an inventory example, not a test of the reported player or a guarantee that a tag describes the actual audio.
