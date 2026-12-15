# Verify caption background preferences against rendered playback

A transparency setting can be selected even when the player continues to draw an opaque box. Verify the setting and what appears on screen separately. A transparent box is not automatically easier to read, so test against bright and dark picture areas.

1. **Match the fixture.** Pick an authorized sample with caption cues on both bright and dark scenes. Record the exact cut, track, device, player and viewing mode. Distinguish the fill behind the letters from a text outline, a full caption-window fill, or graphics already in the video. Check whether turning selectable captions off removes the suspected background.
2. **Change one setting at a time in an approved test.** Note any system caption setting and any separate player setting. Keep a reference of the previous values. Check which control exists, whether it saves, and whether playback changes. If the control is absent, do not call that an ignored setting; if it saves with no visible change, record that observation without claiming the cause.
3. **Check both scenes and reopen playback.** Compare the same cues at the same timestamps. Check whether letters are readable and whether the previous or changed background reappears after opening the video again. If transparency harms readability, retain a readable option rather than making transparency a universal requirement.
4. **Leave the source intact.** If the issue is player rendering, do not rebuild the caption track or change its timecodes solely to work around a preference mismatch. Record the affected surface and known-good reference.

| What you observe | Record it as |
| --- | --- |
| Suspected box remains with selectable captions off | Check whether it is part of the picture or another overlay |
| No corresponding preference control | Control unavailable on that surface |
| Preference saves but the same cue looks unchanged | No rendering effect observed |
| Background is transparent but text disappears against a bright area | Rendering changed; readability needs review |
| Correct appearance until the video is reopened | State not retained in the tested path |

**Example:** An invented player shows a solid box behind the same line before and after selecting the system’s transparent option. The app offers no background control. That's evidence of no visible effect on that player, not evidence that the caption file contains a mandatory opaque box.

[Morphe issue #6443](https://github.com/MorpheApp/morphe-patches/issues/6443) is a viewer report about caption background transparency after a release change, not a confirmed diagnosis. This checklist was exercised against 12 synthetic decisions; no device, media or app version was tested.
