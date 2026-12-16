# Verify a transcript export before any source-audio cleanup

A “transcription complete” badge does not prove that the recipient has the approved export. A transcript or summary also cannot replace audio when someone needs to check the exact words, timing or speaker. Treat export verification and source disposition as separate decisions.

1. Check the policy and authorization first. Identify the owner, approved storage location, any retention deadline or hold, and whether source audio is still needed for QA or an approved re-export. If requirements are unclear, stop and ask the responsible owner. Do not extend storage beyond an applicable approved policy just to run a convenience check.
2. Identify the intended deliverables: the current transcript, summary if requested, and any required timed file. Record the recording ID, approved revision, export format and destination. A copied snippet or summary is not a complete export unless it is explicitly the requested deliverable.
3. Reopen the exact exported file at the approved destination, independently of the editing preview. Verify that it is readable, is the intended revision, and covers the expected start and end. For timed files, spot-check cues against the recording. If required, confirm that the intended recipient can access the export without changing permissions.
4. Keep source disposition a separately authorized step. A successful export only supplies one piece of evidence; it does not end a hold or authorize deletion. Do not share source audio or transcripts simply to prove the check happened.

| Export event | Verification decision |
| --- | --- |
| Transcription or summary completed but export never saved | Export unverified. |
| Export cancelled, empty, partial, or cannot reopen | Export unverified. |
| File opens, but the revision is outdated | Export unverified; check the approved revision. |
| Current requested exports reopen and checks pass | Export verified; review retention and authorization independently. |
| Hold, unresolved owner decision, or source needed for QA | Follow policy; do not use export success as a removal trigger. |

[PyScribe #80](https://github.com/tobiaswuerth/pyscribe/issues/80) proposes configurable cleanup milestones. This checklist is a static export handoff example, not a claim that PyScribe implements or verifies any of these gates.
