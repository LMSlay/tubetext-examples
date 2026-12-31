# Reject existing subtitle files as fresh speech-to-text output

A speech-to-text job can complete without creating the subtitle file that the caller expects. An old SRT or VTT with the same base filename is not evidence of a fresh result. This is particularly important when reviewing a video that already has embedded or external subtitles.

In [Subtitle Edit issue #18244](https://github.com/SubtitleEdit/subtitleedit/issues/18244), a user suspected embedded subtitles were returned instead of a fresh transcription. The maintainer reproduced a related **external** file-selection and cleanup bug, fixed in [PR #18252](https://github.com/SubtitleEdit/subtitleedit/pull/18252). That does not establish the embedded-track explanation. The maintainer asked for a repeated check with the same model and settings. Author-credit text alone can also be a hallucination, so it is not sufficient to establish provenance.

## Before starting a job

1. Identify the media, engine, language, expected output path and format. Keep the existing caption assets separately from the intended fresh result.
2. Prefer a unique private work directory per job. If an engine is configured to write elsewhere, record its documented output location and the pre-run identity of any existing candidate files. Do not search the media or application directory for whichever subtitle happens to exist.
3. After the job, accept only an output associated with that run and actual engine input. Check the file identity, producer/run evidence, expected format and parseability. A changed timestamp or an exit code on its own is not enough.
4. When no confirmed new file exists, flag a missing or ambiguous result instead of returning the old caption as new ASR. Keep original or external files untouched. Restrict temporary cleanup to files owned by the current job.

## An illustrative acceptance table

Run B expects VTT for the same audio as run A. All values below are fictional.

| Observations | Decision |
| --- | --- |
| Run A's old external SRT exists; B returned success but produced nothing | Missing output; do not relabel A as B |
| Old SRT exists and B wrote a valid VTT in its private working directory | Accept B's VTT; leave A intact |
| Old VTT is unchanged and no new B artifact was established | Missing or ambiguous output |
| B's private VTT is truncated and cannot be parsed | Reject B's result; retain old files |
| B wrote a valid VTT in an explicitly configured external destination and its run record confirms that new file | Accept the new file; do not sweep that directory during cleanup |
| A and B have identical caption text but B has independently verified new output | Text equality does not disprove a fresh transcription |
| B's caption includes an author-credit cue identical to an embedded cue | Investigate the source; still require engine provenance, not just the text |

When provenance remains uncertain, compare the saved embedded-caption export and the reported transcription against the same media. Compare actual text, cue times and the engine log; avoid treating a few common words or credits as proof. A controlled rerun from an authorized audio-only copy can help isolate the input path when a new run is justified, but it is not a free or automatically necessary step.

For saved [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) results, retain the video identifier and returned source field (`captions` or `ai`, when present), together with the run reference and artifact identity. A caption result can be correct for a caption-first request, but should not be relabeled as independently generated speech recognition. If a later job exports TXT and timed subtitles, also check [the complete export bundle](verify-transcript-export-bundle-after-interrupted-rerun.md). The public output does not expose a local editor's internal temporary-file selection, cleanup or engine log.

These are static acceptance examples, not a test of Subtitle Edit or TubeText, and no Actor, ASR or source-media download was run.
