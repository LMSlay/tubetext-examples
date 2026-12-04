# Keep narration directions out of the spoken transcript

A narration script can contain both words and performance directions. A viewer transcript should tell readers what the rendered audio actually says, not copy every token given to the speech generator.

[ElevenLabs documents audio tags](https://elevenlabs.io/docs/help-center/product/core-capabilities/text-to-speech/how-do-audio-tags-work-with-eleven-v3-and-v4) for Eleven v3 and v4, and [its examples note](https://elevenlabs.io/blog/v3-audiotags) that a model may sometimes speak a tag instead of interpreting it. Treat a direction as intent until you check the audio. In a structured pipeline, keep the authored text, direction metadata, and rendered time track separate.

| Synthetic case | Transcript decision |
| --- | --- |
| Input: `[whispers] Click Export.` Audio whispers only “Click Export.” | Put “Click Export.” in the spoken text. Keep the whisper direction in production metadata; add an editorial accessibility cue only if the caption policy calls for it. |
| The presenter says “type open bracket, pause, close bracket.” | Keep those spoken words. A blanket bracket-removal rule could also delete literal bracketed examples from text exports. |
| The generated audio unexpectedly says “whispers” out loud | Flag a narration defect. If distributing an as-heard transcript, do not silently remove the word. If the audio is fixed, update the transcript and timings against the new render. |

For a finished video, spot-check the audio at each suspicious direction and compare the timed SRT/VTT against the text or Markdown export. If audio and timed captions are already correct and only the plain text has control tags, fix the text export rather than paying to transcribe again. Keep deliberate accessibility descriptions such as meaningful laughter distinct from TTS control markup.

For supported authorized public sources, [TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) can supply script and visual context to review alongside the original video. It cannot validate a generator's unpublished script, correct the generator's export, or replace checking the audible result. These examples are fictional; no speech generation or Actor run was performed.
