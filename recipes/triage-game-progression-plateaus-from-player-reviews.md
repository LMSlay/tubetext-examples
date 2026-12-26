# Triage progression plateaus from Steam reviews without confusing playtime with completion

Players may dislike a game because upgrades stop too early, because repeated tasks feel unrewarding, or simply because they expected a different genre. These are different hypotheses, even when all appear in negative reviews.

## 1. Keep the game's promise, the reported symptom and the build separate

A public example: in a [December 2026 Steam discussion](https://www.reddit.com/r/Steam/comments/1ys808i/whats_your_worst_steam_purchase_of_2026/), several posters described a lunar cleaning game in different ways: some reported a perceived technology plateau very early in the cleanup process, others disliked repeated factory building or expected a cleaning-focused experience. The [Moon Sweepers store page](https://store.steampowered.com/app/5335510/Moon_Sweepers/) includes cleaning, multiplayer and automation-related tags. The [developer news](https://steamcommunity.com/app/5335510/allnews/) describes a December 17 update adding and expanding factory and research systems. Neither a current store page nor a patch announcement proves what a specific player saw, which build they played, whether they finished a level, or that a particular advertisement caused their expectations.

For your own game, retain the app ID, review date, language, recommendation, quoted symptom or traceable evidence, time played at review, and build only when explicitly reported or verified. Capture the public store description at the time of collection. Keep the actual version of the store description at purchase unknown unless you have evidence of it.

## 2. Code symptoms with distinct labels

Use multi-label categories, not a single sentiment score:

- **Progression plateau:** a player reports an identifiable upgrade threshold or missing next unlock.
- **Repetitive loop:** reports repeated actions without satisfying new choices or rewards.
- **Genre expectation:** explicitly wanted a different style of play.
- **Technical blocker:** crash, broken save, controls or another specific issue.
- **Enjoyment / counterexample:** explicitly enjoys the mechanic.
- **Unspecified:** general praise or dissatisfaction with no usable symptom.

A reported milestone is a candidate for reproduction, not a verified progression metric. A player can report both a plateau and repetition, or enjoy the same loop others dislike.

## 3. Worked example: fictional rows, not actual game data

| Row | Type/status | Hours at review | Reported symptom | Labels | Build |
|---|---|---:|---|---|---|
| A | review/ok | 3 | Last upgrade at 1% cleanup; repeat the same route | Plateau, Repetition | Unknown |
| B | review/ok | 10 | Repeat the route; no mention of tech cap | Repetition | Unknown |
| C | review/ok | 2 | Expected cleaning, not production lines | Genre expectation | Unknown |
| D | review/ok | 1 | Game crashes before the first mission | Technical blocker | Unknown |
| E | review/ok | 8 | Enjoys repeating cleanup routes | Enjoyment | Unknown |
| F | review/ok | unknown | Unhappy; no detail | Unspecified | Unknown |
| G | game/ok | — | Summary row | Exclude | — |
| H | review/error | — | Retrieval failed | Exclude | — |

Six usable review rows: one explicit plateau, two repetition, one expectation, one technical blocker, one enjoyment, one unspecified. Seven label occurrences across six reviews are expected; they are not seven players. Row B has ten hours, not evidence of ten percent completion. Row F's missing playtime is not zero. An error row is not a dissatisfied customer.

Retain the chosen filters, retrieval timestamp, inclusion counts, missing fields and an available source reference. Use a native review identifier if documented and available, and do not invent one or claim that these bounded rows are a unique-player population. The [Steamworks review-list documentation](https://partner.steamgames.com/doc/store/getreviews) explains review query filters. Review counts and recommendations are not game telemetry, actual revenue, churn, or refund rates.

## 4. Turn reviews into a reproduction plan, not a sales forecast

For a verified plateau report, reproduce the described milestone on the matching version and compare elapsed time, remaining content, upgrade availability, and repeat-loop variety. For an expectation report, compare the intended audience, historical store copy and actual early gameplay. For a technical blocker, follow the relevant bug-triage path. If build, save state or milestone is not verified, mark it as a question for QA instead of blaming a patch. Use authorized aggregate playtest/telemetry data to measure actual progress and retention.

[TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper/output-schema) documents review text, language, review date, recommendation, playtime at review, purchase/free-copy indicators and optional insight rows. It can support a bounded review triage, but it does not expose a player's actual milestone, game build, historical store promise, refund transaction, or private telemetry. Check [current pricing](https://apify.com/tubetext/steam-reviews-scraper/pricing) before running it. This is a static example: no Actor or game was run; no customer contacted; no actual player statistics or commercial results claimed.
