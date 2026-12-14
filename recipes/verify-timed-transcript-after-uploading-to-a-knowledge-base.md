# Verify a timed transcript after importing it into a knowledge base

A transcript can be present in a knowledge base while its cue boundaries or timestamps are missing from the evidence a reader gets back. Keep the original caption file and test what the destination actually retrieves.

[Microsoft Teams lets authorized users download transcripts](https://support.microsoft.com/en-us/teams/meetings/start-stop-and-download-live-transcripts-in-microsoft-teams-meetings). In [KiroCrew issue #52667](https://github.com/kirodotdev/KiroCrew/issues/52667), a user reported that their dashboard refused a Teams WebVTT file and that their workaround lost the format for downstream tools. This is one reported case, not an import test or a claim about every version.

## Verify three separate results

1. **Accepted:** Check that the destination officially supports the intended format and that the exact file and revision were accepted. Keep the original VTT or SRT unchanged and separately accessible to authorized readers. Confirm the knowledge-base audience is permitted to see the transcript. If the format is refused, use a supported route or keep the timed source outside the index; don't defeat the upload restriction.
2. **Indexed:** Find a distinctive cue near the end, not just the upload name or opening text. Check language, exact wording, and any speaker name the source explicitly provides. Look for stale duplicate files or revisions before treating a match as current.
3. **Citable:** Ask for a phrase that occurs twice, then check whether the cited occurrence leads to the right version and playback offset. A matching quotation is not enough. If a player is part of the handoff, verify both the opening and closing portions of the returned spot in the delivered recording. In [WebVTT](https://www.w3.org/TR/webvtt/), cue times refer to media playback, not the meeting clock.

## If the destination only supports text

For text search, create a **separate, labeled plain-text export** from the authorized transcript using a supported import. If references matter, include the source revision, occurrence identifier, and explicit ranges with units. This is not a substitute for native timed import or a playable caption file. Do not rename the original file or use a text companion to sidestep a content or access restriction.

Invented example: “Reset the timer” occurs at 00:00:12 and 00:00:42 in revision 2. A citation pointing to the first occurrence does not substantiate what was said in the second. If the index returns the words but cannot resolve the intended range, label the result text-only or the timestamp unverified. Re-transcription does not fix an import or indexing limitation.

Static TubeText example. No files were uploaded and no search index, player, or transcription API was run.
