# Verify MAXQDA transcript playback after import

A transcript that looks complete in the Document Browser can still point to the wrong recording or lose some of its time markers. Check the media and playback before using the transcript as interview evidence.

[Official MAXQDA import instructions](https://www.maxqda.com/help/import/transcripts) support timed SRT and VTT imports. When you supply a matching recording, MAXQDA copies it into the external files folder. The importer discards time markers that go backward in time. Confirm you have permission to copy the recording there before linking it; if not, keep the transcript and playback verification in your approved workflow.

## Before you import

- Record the exact interview ID, media revision, expected duration, and transcript language. Use the recording that was actually transcribed, not a shorter review cut or a different interview with a similar filename.
- Keep the authorized original subtitle file unchanged. In a working copy, check that starts don't go backward, durations are positive, and cue times fit within the recording. An overlap alone isn't proof of a clock reset.
- Check permissions for the project, linked audio or video, and any planned export separately. Permission to analyze text doesn't necessarily allow a media copy.

## After you import

1. Inspect the retained time markers in MAXQDA. Don't assume each source cue or time range survived the import unchanged.
2. Open the recording from the project. Seek to a passage near the beginning, middle and end and confirm both the words and the interview revision. If the links are missing or land in the wrong place, label the transcript as unverified for playback and fix the match before citing timestamps.
3. Check what you're sharing. [MAXQDA's anonymization documentation](https://www.maxqda.com/help/report-and-export/save-project-anonymized?view=normal) says anonymization applies to text documents, not the linked media. Review the recording, file names, memos, linked files and recipient permissions separately. When the approved audience can only see text, prepare an appropriately reviewed text-only handoff rather than sharing a project with reachable media.

**Fictional example:** A transcript starts with markers at 00:12, 00:44 and then 00:05. The words still appear after import, but one marker may not. Check for a mixed clip or reset in the source copy. Don't assume that sorting the markers fixes the relationship between words and audio.

If an approved interview is genuinely missing a transcript and cloud processing is allowed, [TubeText Any Video Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) can provide draft SRT or VTT for supported inputs. Enable the needed output option and review it before import. It does not anonymize interviews or connect to MAXQDA. This example has not copied, imported or shared any recordings.
