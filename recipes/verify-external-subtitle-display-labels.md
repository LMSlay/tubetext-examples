# Verify display labels for external subtitle tracks

The language name in a player menu should identify the captions that actually play. A delivery URL is a locator, not a title; it may contain credentials or other private information.

## Test two approved tracks

1. Use two short test sidecars with distinct approved cue text, for example English and Spanish, and record a stable track ID for each. Keep the explicit display label, locale and locator separate. Use generated test locators with dummy query values, never real access URLs, for screenshots and issue reports.
2. Open the destination player through the actual external-track handoff. For each menu entry, select it and compare the displayed cue at a known timestamp to the approved sidecar. A correct-looking menu alone does not prove the labels are attached to the correct tracks.
3. Reverse the track order, then try a missing label and duplicate human-readable labels. If one interface passes labels positionally, verify they move with the tracks and are not offset by a missing entry. Disambiguate duplicate labels with verified language or purpose; use a safe label such as “External subtitles 2” rather than guessing an unknown language.
4. Check screenshots and any diagnostic output you intend to share. No raw locator, query string, redirect or credential should appear in a user-facing label or shared log. A fetch failure can be reported using a safe track ID and error class. Verify one embedded track separately as a control.

| Observation | Decision |
| --- | --- |
| Language label and rendered cue both match | Pass this handoff. |
| Label looks right but another sidecar plays | Fix track-to-label association before delivery. |
| Label is missing but the generic choice plays the intended cue | Safe fallback; the language is still unknown unless independently verified. |
| The menu or shared output exposes an access locator | Block the handoff for review; use only synthetic locators in reproductions. |

[mpv-android #1379](https://github.com/mpv-android/mpv-android/issues/1379) reports a raw locator appearing where a sidecar label was expected. This static procedure does not reproduce the player issue or assert that a given handoff supports particular metadata fields.
