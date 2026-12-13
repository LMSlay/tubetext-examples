# Check for transcript output-name collisions before a batch run

A batch can finish successfully and still deliver the wrong files. For example, `a/episode.wav` and `b/episode.flac` may both map to `export/episode.srt` when the exporter drops the input folder and extension. A later write can replace an earlier result.

[Whisper PR #2942](https://github.com/openai/whisper/pull/2942) includes a contributor's reproduction. The [pinned original writer](https://github.com/openai/whisper/blob/86098128c0b4f24f0e2aa2994de830614b474227/whisper/utils.py#L85-L101) shows how it derives and opens the output. A [separate NeMo example](https://github.com/NVIDIA/NeMo-Speech.cpp/blob/8b7087bb0612d0612c2335420408a515b656a267/app/transcribe.cpp#L704-L725) illustrates checking the destination paths before the workers start. These examples aren't evidence that every exporter uses the same rules.

1. **Compute final destinations.** Write a small manifest of input ID and revision, language, output format and final path. Check the target's actual case and Unicode behavior. Two different input names can map to the same destination after normalization.
2. **Resolve conflicts before the run.** Use distinct output directories or stable IDs where needed. If an approved file already exists, don't overwrite it without an explicit replacement decision for that revision. Parallel jobs also need separate write locations or a destination-level no-overwrite check; a single manifest check cannot prevent another job from writing later.
3. **Check the handoff.** Match each delivered artifact to its source and revision, then verify known text or a cue against that source. File count, matching names and a successful exit code do not establish that the contents belong to the right source.

For a fictional A/B batch, `export/a-r1.en.srt` and `export/b-r3.en.srt` make the two intended artifacts explicit. If both jobs still resolve to `export/episode.srt`, stop before paying for both. If a batch already ran, inspect the manifest and protect whatever remains before deciding whether a missing item needs to be rerun. Keep private paths and transcript contents out of shared logs.

This is a synthetic checklist, not a live Whisper test or guarantee about a storage system.
