# Verify keyboard replay while editing captions

A reviewer should be able to replay a phrase without giving up their place in the transcript. A replay or seek command changes the media playhead, not the cue timestamps, draft text, caret, or selection.

[Hyperaudio Lite Editor issue #909](https://github.com/hyperaudio/hyperaudio-lite-editor/issues/909) records a request for play/pause and short seeks while the editor remains focused. The reported workaround is reaching for the mouse each time. It is a request, not a resolved shortcut design or a reproduced defect.

## Test focus and playback separately

1. Open an authorized test recording with easily recognized speech before and after a cue. Mark the cue ID, playhead position, text caret or selection, draft text, and approved timecodes.
2. Invoke the editor's advertised replay controls with the cursor still in the text. Verify by listening to the reached phrase, not by trusting a changing play icon. Test play, pause, and the documented forward and back distances. Clamp at the recording boundaries; if a seek cannot be completed, show that instead of claiming it happened.
3. Check typing and navigation first when designing bindings. Space should still insert a space in editable text unless the user explicitly chose a different mode. Respect text selection, browser and assistive shortcuts, alternate keyboard layouts, and input-method composition. Offer a visible focusable control as an alternative; don't require a particular key chord.
4. Check focus in a cue, the editor toolbar, a modal, and outside the editor. A shortcut should operate only in its documented scope. Preserve unsaved text and selection while playback moves. When a running player scrolls the transcript, it should not move the active editing caret to another cue.
5. Save the same draft you reviewed, then compare exported cue IDs, order and timestamps to the approved input. If timing was intentionally edited, review that as a separate change. Playback position is not export timing.

## Synthetic acceptance cases

These are expected outcomes, not a live app or accessibility test.

| Fixture | Expected decision |
| --- | --- |
| Replay at a caret inside a cue | Intended phrase plays; caret and text are unchanged |
| Pause during a selection spanning two words | Player pauses; selection is retained |
| Backward seek from near the start | Stop at the beginning, not a negative time |
| Forward seek from near the end | Stop at the end, not the next media item |
| Space typed into normal text | Insert text rather than trigger playback |
| A configured chord conflicts with text selection | Preserve the text action and offer another control |
| IME composition is active | Do not use the composition keys as transport controls |
| Focus is outside the editor or inside an unrelated modal | Do not hijack the keystroke |
| Browser/player blocks playback | Show a blocked state and retain the draft |
| Player highlights the next cue while editing the previous one | Keep the editing focus where the reviewer left it |
| Seek moves the media but rewrites cue timing | Fail the export check |
| Playback control is available without the key binding | Check it is visible and usable with keyboard focus |

Keep the before and after cue identifiers, media positions, and selection offsets with the test result. Review actual keyboard and assistive-technology behavior on each supported platform before claiming compatibility.
