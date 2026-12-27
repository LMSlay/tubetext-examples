# Plan podcast transcript export before a publishing deadline

A successfully completed transcription is useful only if the editor can open and review the correct artifact before publication. Reserve time for that work, instead of treating the publication time as the processing timeout.

## Set two times

- **Publication deadline:** when the final article, captions, or episode notes must be ready.
- **Transcript intake cutoff:** the earlier time after which unreviewed results are deferred to another approved slot.

Use your own comparable historical observations to estimate queueing, acquisition, processing, export and review time. Do not treat a single fast run as a service-level promise. If measurements are scarce, label the estimate provisional.

The [TubeText Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript) accepts RSS and Apple Podcasts links and documents text, timestamps, optional SRT and RAG chunks. It does not publish the finished episode, render a video or certify that an editor accepted an export.

## Example schedule, not a live run

Fictional times in one local time zone. Publication is at 16:00; reserve 45 minutes for final comparison, proofreading and publishing. The intake cutoff is **15:15**. It is now 14:00. One processing slot is available; assume sequential jobs for this planning exercise.

| Artifact | Requirement | Provisional time from start until export ready | Decision |
|---|---|---:|---|
| A | Required, accepted prior export | Already ready | Preserve and re-open |
| B | Required, missing | 35 min | Start first if authorized |
| C | Required, missing | 55 min | Escalate: B then C would finish at 15:30 |
| D | Optional, missing | 20 min | Defer |

The processing window is 75 minutes. The two missing required exports need an estimated 90 minutes. The plan is infeasible by 15 minutes even before any unexpected delay. Do not promise all items or exclude C silently. Ask the publication owner to agree on a revised deadline or a narrower deliverable. If B finishes at 14:35, only 40 minutes remain until intake cutoff; C still does not fit. A finished artifact arriving at 15:20 may be usable later but is not automatically eligible for today's publication.

## Keep evidence with the schedule

Record the source URL and episode identity, required format, approved input scope, run ID, export timestamp, artifact revision and actual editor acceptance. Keep accepted exports unchanged when later jobs fail. A text-only output cannot silently stand in for an explicitly requested SRT.

The [Apify run lifecycle](https://docs.apify.com/actors/running/runs-and-builds) distinguishes queued, ongoing and terminal states. A [synchronous task HTTP timeout](https://docs.apify.com/api/v2/actor-task-run-sync-get-dataset-items-post) does not by itself stop the underlying run. Check the existing run and storage before considering a new submission. The editorial cutoff is not an Actor abort, and abort or retry does not automatically remove charges. Review the [Actor pricing page](https://apify.com/tubetext/podcast-transcript/pricing) and actual budget before any separately authorized run.

This is a static planning example. No Actor was executed, no runtime or price was measured, and no delivery time or publication outcome is guaranteed.
