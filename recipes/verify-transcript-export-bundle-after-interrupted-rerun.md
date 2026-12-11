# Verify a transcript export bundle after an interrupted rerun

If a job writes TXT, SRT and JSON into the same folder every time, a failed rerun can leave all three filenames present but mix revisions. For a handoff, confirm that the files came from the same completed run.

1. Start with the previous completed run. Record its run ID or export revision, media ID, and hashes of the files you actually handed off.
2. Save a rerun to a separate folder. Do not replace the older files one by one in the delivery folder.
3. Check that each expected file is present, that the files parse, and that their recorded run and media IDs match. For formats without these fields, use an index containing the file paths and hashes. Spot-check one phrase and timestamp across the outputs that support them.
4. After verification, change the delivery index to point at the entire new bundle. If the job stops before then, keep serving the older bundle. If no completed bundle remains, flag it as incomplete rather than guessing from filenames or modification dates.

| Synthetic state | Handoff decision |
| --- | --- |
| Run A completed; A's TXT, SRT, and JSON still match its index | Run A can be delivered |
| Run B stopped; only its JSON was written into a separate folder | Keep Run A; keep B out of delivery |
| Run A's index now points at JSON overwritten by Run B | Reject the mixed bundle; recover Run A from a verified copy if available |
| Run B completed; all the expected files match its new index | Switch the whole delivery to B after the spot-check |

This failure mode is illustrated by a [video editor's stopped-run report](https://github.com/A21-devs/clipwright/issues/246) and a [transcript exporter issue about three output files](https://github.com/norton77930/corpus-ingest-core/issues/28). A matching bundle tells you which output you are handing over, not that all speech was captured correctly.

The examples are static. The checklist can be applied to saved TubeText outputs wherever you export multiple formats; it does not change Actor behavior or require rerunning transcription.
