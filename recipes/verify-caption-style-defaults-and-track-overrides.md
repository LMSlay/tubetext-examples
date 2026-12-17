# Check caption style defaults and track overrides before delivery

A sequence can have a caption style, one subtitle track can override it, and the exported file can still carry neither. Test these as three separate results: the setting in the editor, the style the editor resolves, and what the recipient actually sees.

## Use a two-track fixture

Use two copies of a short synthetic cue, each active from 00:02 to 00:04. Make the text different so it identifies the track you are viewing. Check one track at a time.

| Check | Track A: “The door opens.” | Track B: “La puerta se abre.” |
| --- | --- | --- |
| Sequence default: bottom center | No override; expect bottom center | Explicit override; expect top center |
| Change default to bottom left | Expect bottom left | Expect top center, unchanged |
| Clear only Track B's override | Expect bottom left, unchanged | Expect bottom left by inheritance |

These are expected results for an editor that supports this inheritance model, not claims about a particular app. Save the project and reopen it to check persistence if your workflow depends on it.

1. **Settings or snapshot:** Inspect the sequence default and the override field per track. Record “inherits” when there is no override; a displayed effective value alone doesn't prove an override was set.
2. **Editor preview:** Turn on exactly one track and seek to 00:03. Verify the cue text and placement. Repeat for the other track and after clearing the override. If two tracks render at once, turn off the other track before diagnosing an override.
3. **Delivered artifact:** Inspect each exported track and open it in the actual receiving player. Check whether text and timing survived separately from the placement and style. For plain SRT, treat it as a text-and-timing handoff; do not promise the editor's track styling travels with it. WebVTT can carry [cue positioning settings](https://www.w3.org/AudioVideo/WebVTT-presentation.html), but test an actual export and the recipient's support before relying on it. If a burned-in video was requested, inspect the rendered video with selectable subtitles off.

[Prism #472](https://github.com/Emmyhack/prism/issues/472) asks for script access to separate sequence and track styles and for both to appear in snapshots. This fixture is a static acceptance checklist, not a report that those operations exist or a live editor test. TubeText SRT can supply caption text and timing; it is not evidence of the destination's styling.
