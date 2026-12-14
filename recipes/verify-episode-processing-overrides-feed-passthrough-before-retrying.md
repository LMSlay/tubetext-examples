# Verify a single podcast episode actually left passthrough before retrying

A podcast can play correctly while an explicitly requested transcript is still missing. In [MinusPod #1215](https://github.com/ttlequals0/MinusPod/issues/1215) the operator chose a processing option for one episode, but it returned to a completed passthrough state. The [reported release's processing code](https://github.com/ttlequals0/MinusPod/blob/v2.104.23/src/main_app/processing.py#L355-L377) shows a branch that uses passthrough when that mode is still in effect. A request being accepted is not evidence that processing ran.

1. **Keep the feed default as intended.** Write down the exact episode and audio revision, what you requested, and which outputs would count as success. An episode that only needs normal playback may intentionally remain on passthrough.
2. **Check which mode actually ran.** Use the app's supported status or run details for that specific episode and attempt. Distinguish the chosen menu item, queue acceptance, effective mode and final status. If the app doesn't provide a supported episode-only route, don't switch the entire feed to force one item through.
3. **Open the matching outputs.** For an enabled transcript stage, check that the transcript belongs to this attempt or the expected audio revision. If a detection step is enabled, a completed report with zero findings differs from a skipped step or a missing report. Require review only when the requested workflow actually uses it. Open the original playback separately to make sure the working feed was not replaced by an incomplete result.
4. **Retry only a known missing step.** If work is still queued or running, don't launch a duplicate. If it ended in passthrough, identify a documented scoped processing path or mark it unsupported. If something ran and failed, preserve existing valid output and retry the affected episode or step only when appropriate.

| What you can verify | What it means |
|---|---|
| Request accepted, job not yet dispatched | Pending; acceptance doesn't prove a paid or successful run |
| Completed passthrough, no requested transcript | Available for playback; transcript not delivered |
| A transcript exists, but it belongs to an earlier audio cut | Not evidence of successful reprocessing for this cut |
| Detection report explicitly says zero findings for the selected run | Valid zero for detection, not a guarantee about transcript or review |
| Requested processing output and review are both verified | Accept those outputs and keep the feed unchanged |

Static QA checklist only. It doesn't promise a single-episode override, a fix for MinusPod, automated ad detection, or a free retry.
