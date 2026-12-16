# Check subtitle choices before and after Auto playback

A blank subtitle menu before playback is not proof that the file has no subtitles. When a player chooses a rendition automatically, check the menu twice and compare it with the tracks on the rendition actually played.

## Use an approved fixture

Choose a short video with known subtitle cues and approved alternate renditions. Record the expected language, purpose (for example, full captions vs forced-only), track label and, where available, stable track ID for each rendition. Note the player/version and its default subtitle behavior.

1. On a fresh visit, use **Auto** without starting playback. Record which subtitles the menu offers and which, if any, are selected by default.
2. Start playback without changing that choice. Once the rendition is known, record its ID and compare its approved track inventory with the menu and selected track. If the interface lets you select an explicit rendition, repeat with the same actual rendition and the same subtitle preferences.
3. At a timestamp inside an approved cue, verify what viewers see. If selection failed, try choosing the desired track manually and record that separately from the default. A successful manual choice does not prove the default worked. Repeat with a fresh visit and a previously played item if remembered tracks are part of the workflow.

| Evidence | What it means for QA |
| --- | --- |
| Track absent before play, present and visible afterward | Late menu availability. It still fails if users must be able to choose before play. |
| Track is in the approved inventory but missing after the actual rendition is chosen | Check delivery, discovery and rendition selection; do not regenerate an existing approved track. |
| Menu lists the track after play, but nothing shows during a known cue | Check selected track, cue timing and rendering. The menu is not proof of visible captions. |
| The resolved rendition genuinely has no approved track | Check the packaging or subtitle handoff for that rendition. |
| The actual rendition or its track identity cannot be confirmed | Mark the result unverified; do not infer missing or present from another rendition. |

Public example: [Ether #1573](https://github.com/braedonsaunders/ether/issues/1573) describes an Auto menu missing embedded subtitles before playback; some versions listed them after playback began. The maintainer described a forthcoming adjustment for already-known renditions. This is a static checklist, not a test of that fix or a claim about a released version.
