# Check Cyrillic SRT encoding before debugging the player

If Cyrillic subtitles look wrong, don't pay to transcribe the audio again. First separate three questions: which bytes are on disk, which characters those bytes decode to, and which glyphs your player actually draws.

## Synthetic control

Make a small SRT with one ASCII cue and one Cyrillic cue at known times:

```text
1
00:00:02,000 --> 00:00:04,000
ASCII CONTROL

2
00:00:05,000 --> 00:00:07,000
Синя врата
```

Keep a known UTF-8 copy. If your actual delivery workflow uses a legacy Cyrillic encoding, create a second test copy in that **known** encoding (for example Windows-1251) and label it distinctly. A byte-order-mark comparison is useful only as a separate controlled variant; the presence or absence of a BOM doesn't establish how a given player handles that file. Save any real deliverable separately from the fixture.

## Verify in order

1. **Decode the intended bytes.** Use a trusted editor or decoder set to the expected encoding and compare the text with the intended characters. ASCII working proves little because many encodings share ASCII. If the decoded Cyrillic is already wrong, fix or recover the underlying file before testing player fonts. A file that was decoded wrongly and then saved as UTF-8 can be structurally valid UTF-8 but still contain garbled text.
2. **Convert only a copy when the source encoding is known.** Read it using the confirmed source encoding, then write the result in the encoding your target accepts. Reopen it and verify the actual text, cue sequence and timestamps. Do not guess a legacy encoding, replace invalid characters silently, or discard the prior reviewed copy. If only a corrupted export is available, try recovering the original text from its source first.
3. **Check the exact player and track.** Load the fixture in the delivery player and a known independent viewer. Verify the ASCII cue, the Cyrillic cue and their timing. Correct decoded text with empty squares or missing characters is a reason to test glyph coverage or renderer behavior, not proof of a byte-level issue. If only the destination displays wrong letters, inspect how it chooses or decodes the selected track and check its documented controls. A valid screenshot from another player doesn't prove this one works.

The [WHATWG Encoding Standard](https://encoding.spec.whatwg.org/) describes these encodings and BOM handling for web-compatible decoders; standalone players may differ. The [VLC documentation](https://docs.videolan.me/vlc-user/en/support/faq/faqwindows.html) gives an example of a player-specific default encoding control, not instructions for every device. [Next Player #2202](https://github.com/anilbeesetti/nextplayer/issues/2202) reports garbled Cyrillic despite switching settings and was open when checked. Its exact cause was not verified.

TubeText can provide SRT for supported inputs. This checklist is a synthetic example, not a fix for the player; no reporter attachment, player runtime or TubeText job was used.
