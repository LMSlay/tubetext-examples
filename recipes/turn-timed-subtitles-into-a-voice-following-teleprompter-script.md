# Turn timed subtitles into a voice-following teleprompter script

A timed subtitle file contains words for a viewer and control lines for a player. When a text-only teleprompter reads an SRT or VTT as plain text, it may wait for you to speak cue numbers and timestamps. [Suflyor issue #121](https://github.com/olerast67/voice-teleprompter-android/issues/121) reports this exact failure. Its [import documentation](https://github.com/olerast67/voice-teleprompter-android#features) lists UTF-8 TXT, so make a separate reading copy instead of renaming the subtitle file.

1. **Keep the timed original.** Use an authorized subtitle export for the exact media revision and language. For example, [TubeText's YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast/api) documents SRT output. Only use VTT if you actually have that format.
2. **Extract cue text with a parser for the format.** Keep cue order and dialogue. Discard structural cue identifiers, timestamp/position lines, and WebVTT metadata blocks. Convert emphasis or voice markup to readable text without dropping the words it contains. Don't delete every line made of digits or every line starting with “NOTE”: either can be spoken dialogue. Review tags for speaker changes and bracketed sound descriptions; remove non-speech only when you're sure it isn't meant to be read. Preserve repeats unless you can verify that rolling captions duplicated the same speech.
3. **Save a separate UTF-8 TXT.** A blank line between cues is a useful starting point. Inspect names, spoken numbers and line breaks. If you rewrite or translate the result for delivery, label it as an edited script, rather than changing the retained caption file.
4. **Rehearse across two cues.** Import the TXT into the intended reader. Read out a proper name and a spoken number near a cue boundary. Confirm it doesn't pause for timestamp syntax. If the cue text was empty, malformed, or the wrong language, stop and check the original instead of filling in speech.

Fictional SRT input:

```srt
7
00:00:08,400 --> 00:00:10,100
Mira counted
42

8
00:00:10,200 --> 00:00:11,800
NOTE the spare tray.
```

Expected reading copy:

```text
Mira counted
42

NOTE the spare tray.
```

The sequence number and time ranges disappear; the spoken 42 stays. Test with a small excerpt before exporting a full script. See the [WebVTT specification](https://www.w3.org/TR/webvtt1/) for the difference between cue payloads and metadata. The example is synthetic; this is a handoff recipe, not a live test, new TubeText integration or assurance about native subtitle support.
