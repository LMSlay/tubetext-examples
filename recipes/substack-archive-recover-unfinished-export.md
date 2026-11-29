# Check a Substack research archive before restarting an unfinished export

If a ZIP is missing, inspect the original run before starting over. Full article rows already delivered to the Dataset may still be available even if the package did not finish.

| Read this in the original run | What it tells you |
| --- | --- |
| Default Dataset | Article rows already delivered. Check which are labeled full versus preview or unknown. |
| `OUTPUT.ready` | Whether the manifest's export files were saved. If it is false or missing, do not treat older files as the completed ZIP. |
| `OUTPUT.complete` and `COVERAGE` | Whether the selected traversal finished, and which sources have pending work, errors or resource limits. Complete does not mean every body was public/full or every historical post was exposed. |

If the Dataset is enough, use the saved rows. If you need the unfinished range or ZIP, the [Actor's public documentation](https://apify.com/tubetext/substack-research-archive) describes `resumeFromRunId` for a terminal run with a usable checkpoint from the same user and Actor. Keep sources, dates, grouping and `onlyNew` as before; remove any `previousRunId`. Continuation is a new run and can still stop at its resource limits. The separate `previousRunId` + `onlyNew` mode uses a successful, ready baseline to collect additions; it does not resume pending work.

## A fictional cost comparison

At the documented Free tier with 512 MB per run, this example assumes a $0.005 start each time and $0.004 per newly delivered full article. It does not include credits.

| Path | First run: 20 delivered | New run | Total |
| --- | ---: | ---: | ---: |
| Continue; copy 20, deliver 10 new | $0.085 | $0.045 | $0.130 |
| Start fresh and redeliver all 30 | $0.085 | $0.125 | $0.210 |

Carried rows don't incur a new article fee, but the previous fees don't disappear. Verify actual billed events rather than counting ZIP entries or preview rows. The [current pricing page](https://apify.com/tubetext/substack-research-archive/pricing) and Actor documentation describe the terms.

The Actor documents a broad Apify `FULL_PERMISSIONS` requirement. It is not limited to this archive; review the scope before any use, and never put an account token in Actor input. If you only need a backup of your own publication, start with [Substack’s publisher export](https://support.substack.com/hc/en-us/articles/360037466012-How-do-I-export-my-posts) instead and keep subscriber data private.

No archive was fetched or restarted to produce this illustration.
