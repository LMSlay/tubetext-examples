# Verify each chunk before indexing a transcript

A completed job and a nonempty transcript are not enough to tell whether a recording is searchable. Check the outcome of every declared chunk before sending its text to search, retrieval, summaries, or quote extraction.

## A failure worth checking

A [Speakr operator](https://github.com/murtaza-nasir/speakr/issues/805) reported that three failed transcription chunks in v0.12.1 produced a completed job and an indexing job was queued. In that release, the [exhausted-retry branch](https://github.com/murtaza-nasir/speakr/blob/v0.12.1/src/tasks/processing.py#L1930-L2006) can pass diagnostic text to the merger, and the [completion branch](https://github.com/murtaza-nasir/speakr/blob/v0.12.1/src/tasks/processing.py#L374-L399) can queue indexing. A queued job does not establish what the index ultimately stored. This example is a version-specific report, not a claim about current versions or other providers.

## Check the chunks, then decide what is searchable

1. **Start with the expected windows.** Match each chunk ID and time range to the same media revision, selected audio track, and transcription job. Treat missing, duplicate, conflicting, or stale outcomes as unresolved until reconciled. Do not trust the merged text as the inventory.
2. **Keep statuses separate from speech.** Preserve failure and retry details outside the transcript. An explicit, successful “no speech detected” outcome is different from a failure, a missing result, or confirmed silence. The [Azure batch result documentation](https://learn.microsoft.com/azure/ai-services/speech-service/batch-transcription-get) provides another example of why this distinction matters: it exposes a report alongside result files.
3. **Make coverage explicit.** Only accept a complete searchable transcript when every expected window has a valid outcome and at least some speech is confirmed. If all windows validly report no detections, record that result without creating speech entries. If some windows failed or are unresolved, hold the full transcript; index verified partial ranges only if your workflow explicitly allows it and can show the missing ranges to readers. Never index diagnostics as speech.
4. **Isolate any retry.** Verify the previous attempt's state before retrying, and rerun only failed or unresolved chunks when the provider supports it. If a rerun creates a new revision, recheck the whole manifest before replacing searchable output. Do not silently combine fragments from different source revisions or audio tracks.

## A fictional 90-second check

| 0:00–0:30 | 0:30–1:00 | 1:00–1:30 | Expected action |
| --- | --- | --- | --- |
| Failure | Failure | Failure | Nothing searchable; preserve the three errors separately. |
| Valid speech | Failure | Valid speech | Hold the complete transcript; if partial indexing is allowed, expose only verified speech and show 0:30–1:00 as missing. |
| Valid speech | Successful no-detection | Valid speech | All windows accounted for; index verified speech only. Do not call the middle window silent without audio review. |
| Valid speech | Outcome missing | Valid speech | Coverage is unresolved; do not infer silence or mark complete. |

Before publishing a quote or allowing a model to cite one, play the cited interval against the selected source track. A healthy test returns valid speech from the successful windows, no manufactured quotes for the missing middle, and no matches for the failure diagnostic.

This is a downstream verification checklist. It does not require TubeText or assert that TubeText exposes every field listed above. Use the chunk manifest and attempt metadata available in your own workflow.
