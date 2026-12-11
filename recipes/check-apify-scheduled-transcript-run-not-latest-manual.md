# Check the scheduled transcript run, not just the latest Actor run

Suppose your daily transcript batch is due at 09:00. At 09:20 someone runs a small manual check and it succeeds. The newest run looks healthy, but that doesn't tell you whether the scheduled batch started or finished.

Use the [Apify run list](https://docs.apify.com/api/v2/actors-runs-get) for the intended Actor. In an existing authorized view or read-only API request, find the occurrence you want to check:

1. Record the schedule ID and due time, including the time zone. If a schedule launches several jobs, distinguish the relevant Actor or task and schedule action too.
2. Match `meta.origin` to `SCHEDULER`, `meta.scheduleId` to the intended schedule, and `meta.scheduledAt` to that occurrence. Compare scheduled time before actual start time: a matching run can start late. If those fields are missing, don't assign the run to the schedule from timestamps alone.
3. Inspect the matched run's status. A successful run still needs output checks against its own `defaultDatasetId`. Check the relevant pages and allow for delayed starts before flagging a missing run. If you cannot see the full window or don't have access, leave the outcome unknown.

| Synthetic evidence at 09:30 | Report |
| --- | --- |
| 09:00 scheduled run failed; 09:20 manual check succeeded | Scheduled run failed; manual check succeeded separately |
| 09:00 schedule matches a run that began at 09:09 and is still running | Scheduled run started late and is pending |
| Newest scheduled row is from another schedule ID | Not evidence for the intended schedule |
| No match in a verified complete window | No matching scheduled run observed; check schedule history before rerunning |
| Only a partial list is visible, or schedule metadata is missing | Unknown |

This matters when a workflow uses a “get latest run” helper such as the one in [Kestra's Apify example](https://kestra.io/blueprints/apify-actor-run-failure-sentinel). Keep the helper's latest-run result separate from the daily batch's result. The table uses fictional statuses. It does not start an Actor, create a monitor, or change a schedule.
