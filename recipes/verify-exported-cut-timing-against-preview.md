# Check exported cut timing against the preview

A preview can show different join timing from the export, even when subtitles still follow the right shot in the exported file. Check picture, subtitle, dialogue, and background music separately.

Create an owned test at a fixed frame rate with three clearly different shots and one short subtitle cue near each side of both joins. Add a distinct audio marker for each shot and a separate music-bed marker. Export using the same settings as the intended delivery.

1. Record the preview's actual shot start frames and the exact transition and audio settings. For a static 24 fps example, planned shot lengths of 48, 72, and 48 frames put the starts at 0, 48, and 120, counting from zero.
2. Read the final frames, cue timestamps, and audio markers, not just the export's total. If the output lengths are 46, 68, and 46, starts are 0, 46, and 114. Compare the measured frame difference at each join. Use actual frame timestamps where the rate is variable.
3. If subtitles move with the associated shots but the music markers do not, diagnose the picture/preview mismatch and the music relationship separately. If cues move while the picture does not, test subtitle mapping before changing the edit. A single global offset is not appropriate for drift that changes across joins.
4. Repeat with a silent-clip or still-image control and with deliberately enabled transitions documented separately. Confirm any intentional frame change against the required delivery, rather than assuming all differences are defects.

Static timing examples only, inspired by [Castcut #477](https://github.com/doodersrage/castcut/issues/477). The reporter attributed their measured differences to an audio treatment for eligible joins. This is not an independent run, a universal count, or evidence of a released fix.
