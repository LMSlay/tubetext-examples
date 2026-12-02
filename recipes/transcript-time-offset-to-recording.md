# Align live transcript timestamps with a screen recording

If the screen recording starts before the audio sent to a streaming transcriber, a quote's timestamp can be correct in the audio stream and still open the wrong place in the recording. Figure out where the source audio began before you export cues or make seek links.

1. **Record the position of the first submitted audio sample in the recording.** Use a shared capture timestamp or a matching audio cue. Do not use the WebSocket connection time or the time the API returned the first text. [Deepgram's word timestamps](https://developers.deepgram.com/docs/utterances) start at the beginning of the submitted audio stream.
2. **Map to the matching recording.** In one continuous segment at the same playback rate, add that starting position to both ends of a word or cue. Keep both times and the recording revision in your notes. [WebVTT](https://www.w3.org/TR/webvtt1/) cues use the playback timeline of the media they accompany.
3. **Check the map after a pause or restart.** Deepgram's [KeepAlive guidance](https://developers.deepgram.com/docs/audio-keep-alive) says that time without audio payloads does not advance the transcript clock. If video continued recording while audio submission stopped, map the resumed chunk separately. If the same offset fails near the end of an uninterrupted segment, recheck drift or the source version. Leave a quote's seek time blank if you cannot align it.

### Fictional playback check

The first submitted sample lines up at 5.200 s in the recording. A phrase at audio 1.400–2.100 s belongs at recording 6.600–7.300 s. If the recorder ran through a 3-second pause during which no audio was submitted, the resumed segment in this example uses an 8.200 s offset instead. Replay one phrase on either side of the pause before using the mapping.

Use the timed transcript from the recording itself when possible. For an authorized, already published YouTube recording, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) offers timed export formats; check the timing against that same published version. This recipe does not require or recommend uploading private recordings. No recording or Actor was run for this example.
