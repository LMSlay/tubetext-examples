# Verify long subtitles in the Android app that receives them

Seeing a subtitle export in the Android Sharesheet means a share was offered. It doesn't show that the selected app read the complete file. [BiliScript #238](https://github.com/Edmund724/BiliScript/issues/238) defines untruncated long bilingual SRT, VTT and TXT sharing as an acceptance criterion; it is not a report that every current version truncates them.

## Share the file, not the whole transcript as message text

Use an authorized saved file or, for an app you maintain, a private staged export. Android's [file-sharing guidance](https://developer.android.com/training/secure-file-sharing/share-file) describes using a content URI and a temporary permission for the intended receiver. The [Sharesheet guidance](https://developer.android.com/training/secure-file-sharing/send) covers sending the URI as a stream with an appropriate MIME type. Android's [Binder reference](https://developer.android.com/reference/android/os/TransactionTooLargeException) documents a shared process buffer, not a universal safe size or character limit for pasted text. A file can still be too large for the receiving app or service's own limits.

## Verify both sides of the share

1. Open the exported file locally before sharing. Save its byte count or checksum privately if you expect the recipient to keep an exact copy. Pick checks near the start, around an edit or midpoint, and at the final cue. Include accented or non-Latin characters and both languages in a bilingual fixture.
2. In the actual receiving app, reopen the delivered attachment or completed import. For a byte-preserving attachment, compare bytes or checksum. If the app intentionally imports and rewrites the file, compare cue timings, both languages and the final cue against the source instead. Keep the original as the reference, and do not call a transformed import byte-identical.
3. Check what happens with an unsupported destination, a delayed open, a canceled share, and a file no longer available. Ensure private staged data stays available long enough for the intended read under the destination's behavior; do not solve a permission error by making the file public. If there is no way to inspect the receiver's result, leave delivery unverified.

| Observation | Next step |
| --- | --- |
| Local file is already missing its final cues | Fix the export before investigating the Sharesheet. |
| Local file is complete but the receiver cannot open it | Check type compatibility, URI permission, expiry and receiver limits; reshare the existing approved file if appropriate. |
| Receiver shows an abbreviated preview | Reopen or download the actual attachment before concluding it was truncated. |
| Receiver intentionally imports only one language | Use an approved destination that preserves the required bilingual content. |

If you use a TubeText-generated subtitle, verify the actual file and the receiver, separately from the transcription. An incomplete transfer usually calls for fixing the transfer or export, not paying to transcribe the same audio again.
