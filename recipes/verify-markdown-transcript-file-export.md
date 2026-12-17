# Check whether a transcript tool delivers a Markdown file

A transcript shown with Markdown formatting is not necessarily a downloadable Markdown file. Test the result you actually need: readable text, a reusable file, or timed captions.

Use an owned short video with two distinctive, approved subtitle cues in one language. Put one cue near the start and one near the end. Note the language, the expected timestamp for each cue, and the exact media revision.

1. Check the installed version's documented entry point. A command in the normal palette, a tool in AI chat, and a file-export button are separate capabilities. An entry in a source manifest is not proof that your installed build or plan exposes it.
2. Choose the subtitle language. Compare both known cues with the output, including any time references you need later. A complete-looking chat message can omit the final cue or strip timestamps.
3. If the requested result is a file, export it, then open the resulting `.md` in a plain-text editor. Check for both cues and verify that any timestamp markers or links still work in the destination. If the workflow only lets you copy text, call it manual save, not native export.
4. If subtitles must play in a video player, keep the original SRT/VTT or another format the player supports. A Markdown file with timestamps is not a timed subtitle track.

Report the actual result separately: tool visible or unavailable; text complete or partial; native file exported, manually saved, or not present; timing retained or missing. Don't re-transcribe until you know whether the issue is entry, export, or source coverage.

Static checklist motivated by [Raycast extensions #35370](https://github.com/raycast/extensions/issues/35370). No extension run or feature availability was verified.
