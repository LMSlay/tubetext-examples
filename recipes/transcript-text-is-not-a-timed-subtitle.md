# Transcript returned, but SRT is empty: check for cue times

A readable transcript and a usable subtitle export are separate deliverables. If your transcription succeeds but the response has no timed segments, an empty SRT can be an export failure even when the text is complete.

## Check the response before retrying

1. Save the plain transcript. If the response contains only text, there is no evidence for when each line was spoken. Don't split the recording into equal intervals or use the transcript's reading speed to invent cue times.
2. Check the model **and the response format**. A time-capable API can still return an untimed format. Read the raw response before the export transform, check the units of the start/end fields, and verify whether the values are relative to the full file or one chunk. See the [OpenAI transcription guide's timestamp section](https://developers.openai.com/api/docs/guides/speech-to-text#timestamps) for an example of timestamp support depending on model and format; check your provider before switching.
3. Keep separate outcomes: `transcript ready` and `subtitle blocked: no cue times`. For a recording expected to contain speech, don't count a zero-cue export as delivered. If a timed response already exists, fix the export from that response; use a separate timestamp-capable pass or alignment against the original audio only if the timing is missing.

## A small check before exporting a long recording

Use a short speech sample with a deliberate pause. This synthetic response is valid as text but cannot determine any timings:

```json
{"text":"Open the form. Submit when ready."}
```

If a timed response supplies onset/end values of 1.2–2.1 and 5.4–6.8 seconds, the two cues below preserve the pause:

```srt
1
00:00:01,200 --> 00:00:02,100
Open the form.

2
00:00:05,400 --> 00:00:06,800
Submit when ready.
```

Check that both cues play at the spoken words and that the last cue is within the media duration. For chunked audio, add source offsets exactly once and also check a cue across a chunk boundary. The sample is illustrative, not a live API run. See the [Library of Congress description of SubRip](https://www.loc.gov/preservation/digital/formats/fdd/fdd000569.shtml) for the file structure.
