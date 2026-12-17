# Verify audio stays selected when you change subtitles

When viewers pick a second audio track, changing captions should not silently switch them back to the default soundtrack. A menu that still says “Audio 2” is not enough: check what actually plays.

## Set up a fixture that makes a switch obvious

Use a short clip you own (or a test stream you control) with two separate audio renditions and two subtitle tracks. Put recurring, distinct spoken markers on the audio, such as **“track one”** and **“track two”**. Give each subtitle track an unmistakable cue, such as **[S1]** and **[S2]**, in the same time interval. First select each track on its own and verify that the expected marker is audible or visible. Use the same stream, rendition group and playback session for the test below.

## Change one choice at a time

| Action | Expected sound | Expected on screen |
| --- | --- | --- |
| Select non-default audio A2 and subtitle S1 | “track two” | [S1] during its cue |
| Change subtitles from S1 to S2 | “track two” | [S2], not [S1] |
| Turn subtitles off | “track two” | Neither cue |
| Turn S1 back on | “track two” | [S1] during its cue |

Check during the intended cue interval. Wait for the next audio marker after the selector settles, and repeat across a segment boundary if testing live playback. Note the steps if it changes back after only a short delay. If the application exposes current track IDs, record them alongside the sound and cue, not in place of them. Compare IDs within the same rendition group; a display label or array index can outlive a track-list refresh.

**Fail example:** The player shows A2 and S2, but “track one” is audible. Log the player version, stream type, action, approximate playback position, audible marker and visible cue. Test a channel change or restart separately: persistence across sessions is a different question.

The [HTML Standard media model](https://html.spec.whatwg.org/multipage/media.html#media-elements) describes distinct audio and timed-text tracks; browser APIs and player controls vary. [A public player report](https://github.com/Amitk2108/tiviate/issues/137) is the scenario source. This checklist and its markers are synthetic, not a reproduction on that player, and do not identify its root cause. TubeText transcript and subtitle exports can supply subtitle material for supported sources; they cannot prove which audio rendition another player actually plays.
