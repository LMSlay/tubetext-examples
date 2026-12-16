# Verify SRT export after reopening a subtitle project

If captions appear in the editor but the program crashes while exporting SRT, check the export separately from transcription. Don't regenerate the captions or overwrite a known-good file just to see whether export works.

1. Copy the project and keep the media and last good SRT unchanged. On the copy, start with an authorized clip and two or three approved cues. Include an edited line, multiline text and a non-ASCII character.
2. Export to a new path. Save and close the project, reopen that same copy, and export to a second new path. Note the app and OS versions and whether the app completed, reported an error or crashed. A filename appearing on disk doesn't prove the write finished.
3. Parse each finished file and compare the cues against the approved project: count and order, start and end times, and complete text. Check the last cue explicitly; a truncated export can still parse if it stopped between cues. Normalize line endings for the comparison, not text or timing changes.
4. Play or import the verified export in the delivery tool. If only the reopened export fails, keep both outputs and document the shortest reproducible sequence. If neither export works, recover from an approved prior file or the editor's supported recovery path. An independent transcription can help as a comparison, but it won't recreate manual edits.

[Concat #1068](https://github.com/jub0t/Concat/issues/1068) reports this failure pattern. Ten synthetic checks exercised cue comparison with different line endings, multiline and non-ASCII text, and deliberately missing or altered cues. No editor, operating-system behavior, or actual crash was tested.
