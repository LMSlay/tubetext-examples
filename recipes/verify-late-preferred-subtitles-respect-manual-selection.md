# Check late preferred subtitles without overriding a manual selection

A fallback can start playing before a preferred-language track finishes loading. Test automatic startup separately from a player's explicit subtitle choice.

1. Use a fixture with a known fallback and a preferred track that you can delay. Check preferred available at startup, preferred arriving after playback begins, and preferred never arriving. Define the expected policy first: either defer the startup decision for a bounded time or allow a temporary automatic fallback and upgrade when the preferred track is ready. Don't confuse a track appearing in the menu with it being rendered.
2. Repeat from the same starting conditions, but manually select the fallback, select a third track, or turn subtitles off before the preferred track arrives. None of those explicit choices should be overridden by a late automatic result.
3. Switch episodes while the first track request is pending. Verify that the late arrival from the previous episode doesn't change the active episode's choice. Also test seeking and returning to the automatic setting intentionally.
4. Record the selected track ID, whether selection was automatic or manual, the active playback session, and a recognizable rendered cue. Check the actual delivery player, not just labels or state updates. If the language is wrong but the preferred track works when selected manually, check selection before replacing or retranscribing any approved track.

[NuvioTVSmart #2207](https://github.com/NuvioMedia/NuvioTVSmart/issues/2207) reports English fallback remaining selected on a Tizen device after a preferred Polish track becomes available. This static checklist does not independently reproduce the device behavior or claim a released fix.

*TubeText*
