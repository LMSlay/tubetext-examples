# Check that two subtitle tracks can be turned on and off independently

Two subtitles can be visible without the player having two working track controls. Verify the active menu state and what is actually drawn, using subtitles you can identify at a glance.

[AIOStreams #2194](https://github.com/Viren070/AIOStreams/issues/2194) describes a configuration with a secondary track but a playback menu that only controls the primary track. The matrix below tests the requested behavior, not the current capabilities of that or any other installed player.

Use an authorized video without burned-in text and two separately selectable subtitle tracks. Give both a cue at **00:03** with different test labels, such as “Primary test: ready” and “Prueba secundaria: listo”. Choose neutral visible positioning if the player supports it so overlap does not hide a track.

| Action | Menu should show | At 00:03 you should see |
| --- | --- | --- |
| Start with both tracks off | Neither active | No test label |
| Enable primary | Primary active | Only the primary label |
| Enable secondary | Both active | Both labels |
| Disable only secondary | Primary stays active | Only the primary label |
| Enable secondary again, then choose global Off | Neither active | No test label |

Repeat by disabling only the primary while dual subtitles are on. The remaining track should still render; some apps may move it into the primary slot, so check the label and track identity rather than assuming the slot name stays the same. Separately check reopen/resume against the player's promised persistence behavior; not every player is supposed to remember both choices.

If a label remains after Off, check whether it is baked into the video or rendered by another overlay. If both checkmarks are active but only one label shows, review overlap, track identity, file support and the active cue before blaming the toggle. An option in a config file, two files on disk, or a checkmark alone is not proof of two independently working tracks.

TubeText can supply caption text and times as an authorized fixture. This is a static playback checklist; it does not show that TubeText translates or multiplexes subtitles, or fixes a player's controls.
