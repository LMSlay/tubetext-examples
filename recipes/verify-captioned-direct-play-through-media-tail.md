# Verify captioned direct play through the end of a video

A video can reach the credits after falling back to transcoding. If the requirement is direct play with captions, check the actual playback mode as well as the final caption, picture and audio.

1. Preserve the source. Choose an authorized test video with a distinct last caption and audible or visible markers near the end. Record the player and server versions, container, track selection, and any default or forced flags. Avoid changing those flags on the original.
2. Compare the same media with its embedded caption selected, with equivalent external captions selected if supported, and with captions off as a diagnostic control. Confirm which track actually played; automatic selection can pick a different one. Don't present turning captions off as an accessibility fix.
3. Let each run play across the suspected failure point to the end. Note playback mode at the start and later during the run, and check the session log for mode changes and the first error. Verify the final caption, audio and video separately. A player that recovers by transcoding completed playback, but did not maintain direct play. If the mode wasn't observable, leave that result unknown.
4. Repeat with another supported player if available. A difference points to a delivery-path interaction, not proof that the subtitle track, container or player alone is at fault.

[Wholphin #2360](https://github.com/damontecres/Wholphin/issues/2360) reports a direct-play-to-transcode fallback near the end of captioned MKV playback. Eight synthetic outcome checks distinguished observed direct play, fallback, incomplete media and missing mode evidence. No hardware, player, container or server was tested.
