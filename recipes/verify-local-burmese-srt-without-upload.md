# Check a local Burmese SRT without uploading it

A subtitle file can open as text yet look wrong in the player. Check local import, on-screen shaping, and delay on the device where the viewer will watch.

Save this synthetic fixture as UTF-8 and use an owned video at least eight seconds long:

```srt
1
00:00:02,000 --> 00:00:03,500
မင်္ဂလာပါ

2
00:00:05,000 --> 00:00:06,500
ကျေးဇူးတင်ပါတယ်
```

1. Use a player that documents loading a local SRT. Pick the file from device storage. If the app only offers online subtitle search or requires posting the file, this route fails the local-import requirement. Do not upload real captions to work around it.
2. If claiming offline operation, repeat with the fixture and video already on the device and network access off. A picker or a successful online test does not prove offline playback. This test does not establish what the app may send when online.
3. Look for both complete cues at 2 and 5 seconds. Compare their visible glyphs with the same text rendered in a trusted local viewer. Check for boxes, missing marks, and broken shaping; if available, try another supported Myanmar font before changing the text.
4. Apply a subtitle offset intended to make both cues appear one second later. Verify cue starts near 3 and 6 seconds on actual playback; use the observed direction rather than assuming what the setting's plus or minus sign means. Reset the offset and verify the original timing.

Report import, offline playback, shaping, and delay independently. If only a different player passes, that is an alternative, not evidence that the requested player works.

Static fixture, no device or player run. The [NuvioMobile request](https://github.com/NuvioMedia/NuvioMobile/issues/3057) motivated this check; it is not evidence of support.
