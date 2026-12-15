# Verify an imported subtitle font survives profile sync

A subtitle can still display after the player falls back to its default font. Check what the destination actually renders before editing or re-exporting the subtitles.

1. **Use a fixed test cue.** Note the exact video cut, subtitle track, expected font, and time range. Use a cue with visibly distinctive letters or numerals. Confirm each device has an authorized copy of the font and can render the cue before any sync. Matching family names do not prove the same font file or variant is installed.
2. **Separate the imported file from the saved selection.** Where the app exposes details, verify that the imported asset is present and the saved selection points to a valid font on that device. A reference created during import might be local to that device. Finding the same font file on the second device does not prove a synced setting points to it.
3. **Recheck actual playback after normal sync and restart.** On both devices, play the exact cue after the supported settings sync has finished, then again after closing and reopening the app. Note separately whether the asset still exists, whether the same setting is selected, and whether the cue visibly uses the expected font. If a fallback appears only for certain letters, compare with a simple supported-character sample before attributing it to profile sync.
4. **Avoid replacing a good subtitle file.** If the text and timing still match and only the font changes, review the player configuration and local font reference first. Do not reset a shared profile or sync fonts someone is not licensed to copy. If the selected font or renderer is not observable, report the check as unresolved instead of claiming a pass.

| What you can confirm | What to investigate next |
| --- | --- |
| Font file absent on one device | Asset availability |
| Font file present but saved selection points elsewhere | Settings or local reference mapping |
| Selection looks correct but requested glyphs fall back | Coverage or actual renderer |
| Both devices visibly match after sync and restart | Those cue samples pass |

[NuvioTV issue #5236](https://github.com/NuvioMedia/NuvioTV/issues/5236) reports a custom subtitle font reverting after restart when settings sync. Its [font import source](https://github.com/NuvioMedia/NuvioTV/blob/dev/app/src/main/java/com/nuvio/tv/core/player/SubtitleFonts.kt#L55-L72) shows per-import ID generation on the development branch. That alone does not prove sync ordering, reproduce the report, or demonstrate a fix. This guide is a delivery checklist, not a TubeText player or font capability claim.
