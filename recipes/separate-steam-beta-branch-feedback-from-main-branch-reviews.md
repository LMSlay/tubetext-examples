# Separate Steam beta branch feedback from main-branch reviews

When a game ships an opt-in test branch alongside its usual release, a review posted after the announcement is not necessarily about the new build. A studio needs actionable themes and reproducible issues, not a before/after chart that silently mixes the two versions.

An example is [The Long Drive's December 25–26, 2026 announcements](https://steamcommunity.com/app/1017180/allnews): the revised engine was released on the optional `new-test` branch while the older game remained on `main`. The developer warned of save incompatibility, announced several changes the following day and asked players to try them. The developer's report of a possible fix for a multiplayer save issue was not proof that all affected players could now load their saves.

## Keep three different evidence streams

| Evidence | What it can establish | What it does not establish |
| --- | --- | --- |
| Developer announcement | Target branch, announced date, described changes, reported fix or known limitation | Who installed the build; whether a fix worked for every affected player |
| Public player review | The reviewer's own words, recommendation, creation date, relevant symptoms and any explicit version description | Actual installed branch/build, sessions, retention, number of affected players |
| Authorized reproduction report | A tested branch/build, environment, steps, outcome, evidence of a fix in that specific test | Population-wide resolution or a change in store rating caused by the fix |

[Steamworks branch documentation](https://partner.steamgames.com/doc/store/application/branches) explains how multiple builds can coexist. [IUserReviewsService](https://partner.steamgames.com/doc/webapi/IUserReviewsService?l=english) documents creation/update timestamps and review identifiers, but the documented review fields do not identify the player's running branch or build. Early Access status is not proof of a particular beta.

## 1. Collect a bounded set of reviews

[TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper/input-schema) accepts a game ID or URL, review limit, language, recommendation and date filters. Most-recent sorting is used for date filters. The following is an illustrative input for the public game ID; **it was not run for this guide**:

```json
{
  "games": ["1017180"],
  "maxReviewsPerGame": 200,
  "sort": "recent",
  "reviewType": "all",
  "language": "english",
  "startDate": "2026-12-25",
  "endDate": "2026-12-26",
  "onlyNew": false,
  "includeGameDetails": false,
  "aiInsights": false
}
```

Keep the observation time, requested date/language/filters and result limits; document any incomplete collection. A count limit or successful run is not full coverage. Use all recommendation types for context; a negative-only sample cannot estimate the share of complaints across recommendations. Current pricing and source restrictions apply to actual runs.

The [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) documents `gameId`, review text, `createdAt`, recommendation, language, playtime fields, developer response and other fields. It does not document a stable per-review identifier, modification timestamp or branch/build field. Therefore the following categories are **analyst annotations**, not built-in output fields or verified telemetry. Where independent lawful source data provides a stable ID or update time, preserve it rather than pretending a text hash is a stable identity. Do not count duplicates as independent reports.

## 2. Classify with explicit branch evidence

- **TEST_REPORTED:** a player explicitly describes playing the named opt-in branch. This is self-report, not verified installed metadata.
- **MAIN_REPORTED:** a player explicitly describes playing the default release. No automatic assignment based on posting date.
- **MIXED_REPORTED:** the review compares first-hand experience on both. Tag the individual claims separately without double-counting the row.
- **UNKNOWN:** no first-hand branch identification; includes ambiguous phrases like “after today's update,” or merely quoting another player's report.
- **EXCLUDE:** wrong game, skipped/error/metadata/insights row, or no usable review text. Keep the reason and never calculate complaint percentages from these rows.

Within each cohort classify the reported issue (e.g., startup, save/load, rendering, controls) separately from preferences or praise. Retain the source text or a minimal excerpt, timestamp and the basis for the label.

## 3. Worked example (fictional observations, not actual game reviews)

All seven valid rows were created during the same two-day sample window. A row represents a review observation, not proof of one unique player. The text below is invented.

| Local observation | Fictional excerpt | Cohort | Issue/evidence |
| --- | --- | --- | --- |
| R1 | I switched to new-test and the game crashes on startup. | TEST_REPORTED | startup; unresolved report |
| R2 | I use new-test. Loading a fresh multiplayer save shows the wrong door. | TEST_REPORTED | save/load; unresolved report |
| R3 | I'm still using the normal main branch and steering is fine. | MAIN_REPORTED | controls; positive observation |
| R4 | In main my save opens. In new-test my old save doesn't. | MIXED_REPORTED | main load succeeds; test old-save behavior |
| R5 | Since the update, my FPS dropped. | UNKNOWN | performance; branch unknown |
| R6 | Someone says the new-test shader is fixed. I haven't tried it. | UNKNOWN | second-hand claim; not a retest |
| R7 | I tested fresh multiplayer save loading on new-test after the patch and now it works on my setup. | TEST_REPORTED | save/load; reported successful retest, build ID unknown |

The sample contains 3 test-reported rows, 1 main-reported row, 1 mixed row and 2 unknown rows. A separate mixed row has two branch-specific claims but is still one review observation. An optional index or summary row, a failed request and a wrong-game review are not members of the sample.

For this toy example, R2 and R7 both concern multiplayer save behavior but may be different reports, machines, save states and builds. Mark **reported retest on one setup**, not “R2 fixed” or “all multiplayer save bugs resolved.” A known incompatibility such as old saves not being supported is distinct from an unexpected failure loading a new save. The full population of users on each branch is unknown, so no branch failure rate or causal effect on Steam ratings can be calculated.

## 4. Turn reports into a reproduction queue

Maintain a small issue table with the original evidence reference, branch evidence level, issue category, whether expected by the patch notes, actual build if supplied through an authorized report, reproduction steps, environment, and fix status. Leave missing build/environment fields blank. The developer can use authorized internal test logs and bug reports to verify a build-specific fix; public review collection is not a replacement for that verification.

A useful weekly brief contains the counts of sampled observations by branch label, a separate unknown/mixed group, top explicit symptoms, known limitations, and unvalidated fix claims that need retesting. It should not combine an announcement and a positive review to infer a global fix. Keep all sample denominators visible and avoid ranking branches when their installed-user denominators are missing.

Documentation checked December 26, 2026. The example is static and synthetic; it did not run an Actor, inspect a player's device, collect live game reviews, or reproduce a game defect.
