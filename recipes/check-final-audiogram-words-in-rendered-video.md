# Find where the last words of an audiogram went missing

The last words can be present in a transcript editor and absent from the exported video. Open the exported file itself before paying to regenerate text. In this [Adobe Podcast community report](https://community.adobe.com/bug-reports-807/audiogram-export-cuts-off-the-final-words-of-the-transcript-even-though-they-appear-in-studio-editor-1660038), the editor had the words but the exported MP4 did not. The report is evidence of the symptom, not proof of its cause or a TubeText defect.

## Check the last cue against the final media

1. In the exact source revision used for export, find the last spoken phrase, listen to it, and note the last cue's start and end. If the clip starts in the middle of a longer recording, compare cues using the clip's timeline, not the original episode clock.
2. Inspect the final MP4 near that cue, play through its end, and record whether the phrase is audible and whether it appears visually. If captions were meant to be burned in, a separate SRT showing correctly doesn't prove the text was rendered.
3. Compare to one preceding complete cue as a control. Record the source cue, which words were missing, and the export revision. If you test a longer clip end on a copy, check both the text and the final audio again. Don't assume added padding always fixes the exporter.

| Fictional result | What to check next |
| --- | --- |
| Last words absent from original transcript but audible in the original audio | Inspect the source transcript or caption selection first. |
| Original text and audio complete; video ends before the last words, audio also cut | Check trim or export duration before changing the transcript. |
| Final audio complete; expected burned-in words missing | Check the caption render or timing, not the transcription model. |
| MP4 contains the expected burned-in words; only preview is missing them | Check the preview/player rather than asking for another transcript. |

[Adobe Podcast's FAQ](https://helpx.adobe.com/podcast/adobe-podcast-faq.html) covers editor and export features. If you need a separate reference transcript for a supported, authorized recording link, [TubeText's Podcast & Video Actor](https://apify.com/tubetext/any-video-podcast-transcript) can export text and, when selected, subtitles. It cannot fix a third-party MP4 renderer. This is a static checklist; no Adobe or paid Actor run was performed.
