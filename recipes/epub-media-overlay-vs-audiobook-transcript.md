# A timed transcript is not an EPUB Media Overlay

A transcript cue says when words appear in an audio file. An EPUB Media Overlay points to a specific location **inside an edition of the ebook**, as well as to the corresponding audio range. Use a transcript as evidence for alignment, not as a drop-in Media Overlay.

The [W3C EPUB 3.3 specification](https://www.w3.org/TR/epub-33/#sec-media-overlays) connects XHTML and audio through SMIL. In this synthetic example, a transcript cue says “The lantern went out” begins at 12 seconds. For the matching edition, the overlay also needs the correct text target:

```xml
<par>
  <text src="chapter02.xhtml#lantern" />
  <audio src="chapter02.mp3" clipBegin="12s" clipEnd="16s" />
</par>
```

This is a fragment only, not a complete EPUB or SMIL file.

- If the edition has the same line twice, a text match alone can't choose between two XHTML anchors. Check the surrounding words and verify a seek.
- If an abridged recording skips a paragraph, leave it unaligned unless you have other evidence. Copying the preceding timestamp would point to the wrong audio.
- If the publisher already provides an overlay for the same edition and narration, start there. Check the XHTML target and audio file together; a different narration can shift the offsets even when the text hasn't changed.

For an authorized supported recording missing timed text, a transcript such as the [TubeText Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript) output can help locate phrases. It does not produce EPUB overlays, infer your edition, or make private or protected inputs eligible. No ebook, audio or Actor was used. For recordings that have changed, see [checking timestamps after an audio edit](podcast-transcript-audio-version-timestamps.md).
