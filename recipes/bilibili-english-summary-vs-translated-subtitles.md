# Bilibili: an English summary is not an English subtitle file

You need to brief an English-speaking editor on a Chinese video. If the editor only needs the gist, an English summary can be enough. If the editor needs English captions that follow the speech line by line, the summary is the wrong artifact.

- The [Bilibili Video Transcript input](https://apify.com/tubetext/bilibili-video-transcript/input-schema) documents `englishSummary` for an English title, short summary, key points and tags. It doesn't promise a translated SRT or VTT.
- Use `includeSrt` or `includeVtt` for timed subtitle output from the transcript. Check the language and timing before delivery. If you need translated subtitles, make a separate translation of the timed cues in a workflow you are authorized to use.
- Keep the original cue text, original link and timestamp for quotations. Verify important terms by watching that moment, rather than translating an English summary back into words the speaker might not have used.

**Fictional handoff:** a note says the creator discusses battery life around 02:10. Label that as a topic cue. If the editor wants the speaker's exact claim, verify the audio and preserve the original text, exact time range and a separate translation. If only the summary is missing, inspect the existing transcript and any `summaryError` before rerunning the whole job.

This is an illustration, not an Actor run. Consult the [event prices](https://apify.com/tubetext/bilibili-video-transcript/pricing): transcribed minutes and delivered summaries are separate, and processing or start fees can apply.
