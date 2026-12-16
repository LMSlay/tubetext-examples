# Verify embedded subtitle selection on TV and desktop

When an embedded subtitle appears on a computer but not on a TV, first distinguish a missing track from a track that can be selected but doesn't render. Those are different failures.

1. Confirm both players are receiving the same media revision. Inspect the original and the delivered file or stream separately: a TV playback path may remux or transcode. Record the subtitle track ID, codec, language metadata, default/forced flags, and whether the delivery path actually carries that track. Don't use the title or a matching filename as proof.
2. On both devices, record device and player versions. Check whether the selected track exists in the menu, how it is labeled, and whether a known cue displays at its approved time. A label, even the right one, is not proof that the track rendered.
3. With a short authorized fixture, change one thing at a time. Compare two otherwise identical files with metadata variants the container and player support. Keep the intended language and regional identity in your records even if a compatibility fixture uses a broader tag. Run a separate control for subtitle codec or packaging; don't infer a language-tag bug from a successful playback in a different format.
4. Confirm the same cue at start and after a seek, and switch away and back once. If you try external subtitles as a fallback, disable the embedded track for that check and compare the delivered text and timecodes to the approved original. Do not replace a reviewed track or retranscribe merely to make a menu item appear.

[Nuvio Native Legacy #1125](https://github.com/iqui27/nuvio-native-legacy/issues/1125) reports a Brazilian Portuguese embedded subtitle available on desktop but not on a Samsung Tizen TV. The stated language-tag explanation is a hypothesis. This is a static checklist, not a claim of device testing or a released fix.

*TubeText*
