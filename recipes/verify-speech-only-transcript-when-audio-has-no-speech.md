# Verify a speech-only transcript when the audio has no speech

A successful file write is not proof that speech was recognized. Decide what the job is supposed to deliver before judging silence, music, and background sounds.

1. **Make a small labeled fixture.** Include silence, ambient room noise, music only, clear speech, and speech over music. If the recording has multiple intended channels, put speech on just one channel in a separate copy. Use another file that fails decoding; don't use that file as a silence example.
2. **Check media and channel coverage.** Confirm the requested audio streams and time range decoded. If one expected channel is missing, flag the gap instead of calling the whole recording silent. Compare a short section against the actual audio.
3. **Check the transcript against the requested mode.** For speech-only output, a standalone non-speech marker or empty text is not a speech result. For accessibility captions, verified and relevant sound descriptions may be valid. Don't filter genuine utterances solely because there is music underneath, or delete a spoken phrase because it resembles a marker.
4. **Separate status from artifact.** Keep distinct outcomes for valid speech, verified no speech, and failed or incomplete decoding. Use a neutral status for a verified no-speech result; don't show a transcript-success receipt or hand over an unexplained blank artifact. Check that counts and downstream handling match the actual result.
5. **Validate the last step.** Read back the saved export and spot-check the span with speech and a no-speech span. Log the outcome and media or channel identity without retaining unneeded private audio or text.

[Audex #22](https://github.com/juanchaopan/audex/issues/22) reports auto-listen saving files and showing save notices after noise or music yielded standalone non-speech text. This static TubeText checklist covers the reported distinction; no audio, application, model, or billing behavior was tested.
