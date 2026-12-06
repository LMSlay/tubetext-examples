# Same Apify build tag, different transcript result? Check the resolved build

I maintain TubeText. The run IDs and build numbers below are fictional; no Actor run was started.

Two transcript jobs can use the same named build tag and execute different builds. Before retrying a failed video or comparing output fields, look up the build recorded on each original run. Looking at the current Actor page does not tell you what a previous run used.

| Recorded on the request | Recorded on the existing run | What you know |
| --- | --- | --- |
| `build=latest` | `buildNumber=0.1.234` | This run used 0.1.234 |
| `build=latest` | `buildNumber=0.1.235` | The tag was the same, but the run used a different build |
| No build selected | Build number not recorded in your workflow | Fetch the original run record; don't assume today's default is the old build |

[Apify's run reference](https://docs.apify.com/api/v2/actors-runs-post) documents the `build` option as either a build tag or build number. If it is omitted, Apify uses the run configuration's default, commonly `latest`. The [run records](https://docs.apify.com/api/v2/actor-runs-get) expose identifiers such as `buildId` and `buildNumber`.

1. Compare the two original run IDs, actual build numbers, non-secret input settings, and output dataset IDs. Keep the receipts separate; don't overwrite the older result with a retry.
2. If you need an authorized reproduction, use the exact build number if it is still offered and access is allowed. Recheck the supported schema and [TubeText YouTube Transcript Fast pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) before starting a new run.
3. A build difference is a clue, not proof of a regression. Even the same build can receive changed source captions or depend on services that behave differently over time. Compare a small matching, authorized sample and report what changed separately.

If the issue is which dataset the client received, see [run response shapes](apify-actor-run-response-shapes.md).
