# Verify selected audio and subtitle tracks after player reload

A subtitle file can be correct and still not display after a media player rebuilds its playback session. Likewise, two audio tracks may share a language and label but contain different material. Test track selection across a reload separately from validating subtitle text and cue timing.

## Record intent and actual selection

For an authorized media asset, record its revision, track kind, source, exact track identity if available, language, role and label. Also record whether subtitles are explicitly off, automatic, or a particular selected track. A language preference is not the same as an exact track choice.

After the player prepares the reloaded asset:

1. Inspect the available tracks again. Resolve the prior selection to an unambiguous current track; do not assume the same ordinal index or displayed language identifies it.
2. If the selected track is absent or ambiguous, flag that result rather than silently treating a different track as equivalent. Preserve explicit off.
3. Check the actual selected track and listen or review representative rendered captions at the restored playback position. Selection metadata alone does not prove audible or visible output.
4. Repeat with embedded and authorized external tracks, a changed order, a missing track, and automatic selection. Keep player/device/version and media revision separate from the result.

[Android Media3 track selection documentation](https://developer.android.com/media/media3/exoplayer/track-selection) explains that track information becomes available after preparation, selection overrides require a matching track group, and a track type can be disabled. Treat the application-level saved identity and the newly prepared player's group/index as separate concepts.

## Invented regression fixture

The following sample represents expected QA outcomes, not actual player test results.

| Before reload | Available afterward | Actual afterward | Result |
|---|---|---|---|
| audio A2, English commentary | A2, A1 (English main) | A2 | selection matches |
| audio A2 | A1, A2 | A1 | wrong track despite same language |
| text T1, external file revision 1 | T1, T2 | T1, visible at anchor | pass for tested anchor |
| text T1 | T2 only | T2 | requested track missing; not a match |
| explicit text Off, preferred language English | T1 available | T1 enabled | unexpected selection |
| text T1 | T1 available | T1 selected, not visible at cue | render unresolved |
| text Automatic | T1, T2 | T2 | verify applicable preference; no exact selection asserted |

A1 and A2 may have the same visible label. Use a stable identity when the asset provides one. If identity cannot be established, mark it unknown. A correct caption export does not resolve the missing-track, wrong-track, or rendering failures above.

## Where TubeText fits

[TubeText YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast) documents transcript, timestamp segments and optional SRT output; its [output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) includes transcript language and source. For media you are authorized to use, keep those source fields, the exact asset version, and the generated subtitle file together. Use the returned SRT as an input to a separate playback QA process. TubeText does not implement Android track selection, preserve a particular player session, verify ASS rendering, or repair decoder fallback.

Related public issue reports describe lost [subtitle selection after fallback](https://github.com/NuvioMedia/NuvioMobile/issues/3199), [same-label audio ambiguity](https://github.com/NuvioMedia/NuvioMobile/issues/3196), and [selected subtitles not displaying](https://github.com/NuvioMedia/NuvioMobile/issues/3197). These are reports, not verified fixes or proof of failure rates. This recipe uses only invented values and no actual player, stream, media download or Actor run.
