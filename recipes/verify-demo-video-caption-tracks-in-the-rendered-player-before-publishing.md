# Verify demo-video caption tracks in the rendered player before publishing

An exported WebVTT file is not proof that the product demo plays with captions. The final page might use a different player, omit the track, or show the wrong language. Check what a viewer can actually select and read.

1. **Match the track to the cut.** Record the intended demo asset and revision, expected caption language and role, and a few known cues. A translated subtitle track is not automatically a same-language caption track that includes the meaningful sounds.
2. **Trace it into the final player.** In an approved preview of the final route, confirm the player is bound to the correct caption asset. The presence of a file in storage or track markup in a page snapshot is not a playback result.
3. **Try it with sound muted.** Use the controls a viewer has. Select the intended language and check a cue near the beginning, after a meaningful edit and near the end. Include a meaningful non-speech sound where the demo needs it to be understood. If a player exposes both captions and translations, test the intended selection rather than relying on the default.
4. **Record what actually passed.** Record route, player, demo revision, track language and cue times. If the page also has a modal or mobile layout with a separate player, treat that as a separate delivery surface. Keep the approved caption file even when a player fails to display it.

| Observation in the preview | Result |
| --- | --- |
| Caption file exists, but there is no track bound to this player | Delivery not verified; check the rendered component binding. |
| Track shows in the menu, but the intended cue does not appear | Selection verified, rendering or cue coverage not verified. |
| Selected track is for a different language, role, or cut | Wrong track, even if it displays. |
| Lines appear at the sampled times, including the intended sound cue | Playback verified for those samples only. |
| Only a markup snapshot was checked | Playback not verified. |

**Example:** A fictional demo has a launch tone at 00:14, a spoken instruction after a cut at 00:39 and a final confirmation at 01:02. If the WebVTT exists but the modal offers no captions, don't re-transcribe. Verify that the modal's own player receives the approved track first.

[preact-components #1932](https://github.com/spy4x/preact-components/issues/1932) reports that a shared DemoVideo component lacks an input for a caption track. The report was not reproduced. [W3C technique H95](https://www.w3.org/WAI/WCAG21/Techniques/html/H95.html) describes using the HTML track element to provide captions. This checklist was reviewed against 12 synthetic outcomes; no component was changed and no media or live player was tested.
