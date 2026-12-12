# Audit meeting transcript history before paying to transcribe it again

An archive migration can show hundreds of imported meetings but leave some transcripts missing, unsearchable, or attached to the wrong occurrence. Verify the existing text first. This walkthrough uses a fictional archive; no account connection, document upload, or speech-to-text run is needed.

A [FluidMeet feature request](https://github.com/altic-dev/FluidVoice/issues/1506) illustrates the distinction: the requester already has about 550 historical meetings and wants to import and search the text without audio. Transcribing again would not add the historical records to FluidMeet or implement its search. Verify the destination's actual import support before moving data.

## Reconcile one occurrence at a time

Keep a local manifest with source workspace, meeting ID, occurrence time including timezone, exact source version or hash, actual transcript status, destination ID, and verification status. A recurring meeting's title and date alone are not safe identifiers. Keep transcript, summary, personal notes, speaker labels, timestamps, audio, and access permissions separate. A transcript can be readable without timestamps or playback; neither a blank record nor a polished summary proves the speech text arrived.

| Existing material | First action |
| --- | --- |
| Transcript and destination can import it | Import the approved copy, then open the transcript and search for a known phrase using an authorized destination account. |
| Transcript but no supported import | Keep the original as a local searchable archive. Do not retranscribe it to work around a missing feature. |
| Transcript job still pending | Recheck that job before paying for a second one. |
| Transcript missing and authorized source audio exists | Verify the exact occurrence and scope, then consider processing only that recording. |
| Transcript missing and no authorized recording exists | Mark the gap; do not reconstruct quotations or invent timing from notes. |

[Wispr Flow's Granola/Otter import guide](https://docs.wisprflow.ai/articles/4484290718-import-your-past-meetings-from-granola-or-otter-into-notetaker) describes its own direction of transfer, export limits, skipped rows and duplicate handling. It is not evidence that a different tool supports the reverse route. Keep a count of attempted, accepted, skipped, conflicting, and content-verified items; do not equate a successful upload with an empty queue or a completed transcript.

## Pilot before copying the full batch

1. Pick one clean occurrence, one recurring meeting with duplicate titles, one manually corrected transcript, one summary-only item, and one pending or skipped item.
2. Check the original and imported first/middle/last text; confirm that a distinctive spoken phrase returns the correct meeting, not just the title. If timing is part of the requirement, verify actual playback against the right recording when it is available. Do not make up missing speaker names, timestamps, or audio.
3. Keep the manual correction and handwritten notes separately. A retry must not replace an approved edit with older machine text or recreate a record deliberately removed from the destination.
4. Check both the intended audience and source/destination access before processing; preserve the original with its existing access restrictions. Check where the local archive is stored before treating it as private. In a team archive, do not assume access to one meeting authorizes exporting all of them.
5. Only send genuinely missing speech for transcription. [TubeText Any Video](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) is an optional route for a supported recording you have permission to submit. It produces draft transcript output, not a historical import or proof of search, playback, or matching access.

Fictional result: 12 meetings were submitted, 10 destination rows appeared, and only 8 allowed users to find the correct speech text. Report **8 verified**, investigate the 2 visible rows without speech, and reconcile the 2 missing rows from the manifest. Do not schedule 4 new transcription jobs simply because 4 rows failed verification.
