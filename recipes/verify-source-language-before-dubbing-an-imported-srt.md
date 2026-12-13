# Verify source language before dubbing with an imported SRT

Importing timed subtitles can save a transcription pass. It does not necessarily set the language of the spoken audio. Before a voice job, make sure the application knows which track is original and which is already translated.

[VoiceStudio issue #4831](https://github.com/debpalash/VoiceStudio/issues/4831) describes a job whose imported cues were translated, but whose voice stage still encountered an unresolved source language. The [released preflight code](https://github.com/debpalash/VoiceStudio/blob/v0.5.10/electron/src/renderer/src/features/dub/dub-source-panel.tsx#L369-L405) checks for a source language in a specific branch. It is not proof that every import fails, or that the reported request followed a particular backend path.

## Check three fields separately

1. **Spoken source.** Confirm the language from the authorized audio or an approved source record. If a later stage requires it, resolve Auto or Unknown while the setting is still editable. Do not infer it from a translated file or filename.
2. **Imported cue language and role.** Check whether the SRT is an original-language subtitle track or already contains the target text. Verify the cut revision and cue times against the audio. If the captions are already in the target language, use the application's supported translated-track path where available rather than translating them again.
3. **Output voice.** Choose the intended target language and any required locale, then confirm the selected voice can read the actual text. If the renderer explicitly supports target-text-only input, it may not require the spoken language; verify this for the route you plan to use.

Translation success is not a voice preview. For a fictional example, a cut with English speech, approved Spanish cues and a Spanish voice has three distinct facts: spoken English, Spanish cues with translated role, and Spanish voice output. Keep that separation through import. On an authorized copy, confirm a short preview says the intended words at the right cue times before accepting or paying for a full job.

If the job already locked the wrong setting, save the approved SRT separately and check the supported edit or reimport path first. Do not overwrite the only approved subtitle copy or repeat ASR merely to fill a field. This checklist uses fictional data and does not establish a live integration or a vendor fix.
