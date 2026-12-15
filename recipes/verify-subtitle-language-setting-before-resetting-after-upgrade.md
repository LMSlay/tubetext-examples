# Check saved subtitle preferences before resetting after an upgrade

A blank or unusable language picker after an upgrade does not show whether the app deleted your subtitle preferences. Separate what was saved, what the settings control shows, and which track the player actually uses.

1. **Start with the known preference.** Note the app version, profile, interface language, expected subtitle language and type, and the delivery device. Use an existing authorized preferences export, backup, or read-only view if the app provides one. Compare the same profile and distinguish an old export from current evidence. Do not save a blank form to find out what it does.
2. **Check the control as a separate layer.** Record whether the label and choices are visible and usable. Note their language and the device layout. An empty label, a clipped control, and a dropdown with no options are useful different observations. None establishes that a stored preference was removed.
3. **Check what the player uses.** Use an authorized file with distinguishable known tracks on the same device and profile, such as a full dialogue track and a forced track in the same language. Record both the selected track and a cue that distinguishes them. If the preferred track is absent from the file, a fallback cannot validate or invalidate the saved value.
4. **Choose the smallest recovery.** If read-only evidence and playback agree, preserve the settings and investigate the control. If approved evidence shows a different saved value, check whether that change is intentional before restoring it. If there is no trustworthy current settings view, leave persistence unverified. Don't reset a whole profile or re-export the subtitles just because the picker is blank.

| Evidence | What to conclude |
| --- | --- |
| Stored value matches; picker unreadable; correct track plays | Control visibility or interaction issue, not proven preference loss |
| Known preferred track missing from the file | Playback test cannot establish preference |
| Saved value unverified; player defaults | Preserve the distinction; do not infer what was stored |
| Saved value confirmed different on the same profile | Review the configuration change before any reset |

[HolyArrs issue #2231](https://github.com/HolyArrs/HolyArrs/issues/2231) reports broken language and type controls after an upgrade. That report is not proof of saved data loss, a reproduced cause, or a deployed fix. This is a workflow checklist, not a TubeText settings feature.
