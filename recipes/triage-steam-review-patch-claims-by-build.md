# Triage Steam patch complaints by branch, build, and save

A review posted after a patch is not proof that the player ran that patch. Two players can report the same symptom on different Steam branches, or arrive on the same branch with different save histories. [Steamworks documents branch-specific builds](https://partner.steamgames.com/doc/store/application/branches). For example, [Hello Games' experimental-branch notes](https://steamcommunity.com/app/275850/discussions/0/682986292644967096/) ask for branch labels and mod details and distinguish main-branch saves from experimental ones.

Use the [TubeText Steam Reviews export](https://apify.com/tubetext/steam-reviews-scraper) to find candidate reports, not to assign the build. Its public description includes review date, language, text, and playtime at review and in total. The documented output does not establish the player's installed build, branch, save history, or mods.

## Hand off a short evidence row

- Record the app, symptom, review date, capture time, and which branch the developer's patch notes refer to. Keep branch and build as separate values; a named branch does not identify a build number.
- Record the build, branch, mods, and fresh or migrated save only when that report identifies them. Mark self-reports as such. Keep review date, observed revision time (if available), and the stated time of the bug separate.
- Maintain separate groups for confirmed reproduction on the target build, candidate reports with partial context, and unrelated conditions. Neither votes nor an official developer reply prove reproduction. For a diagnosis or a fix decision, reproduce the result on the relevant build and save context.

## Fictional examples: patch B42 on the main branch

| Later review or support evidence | What to record |
| --- | --- |
| “Still crashes after today's update” | Candidate report; installed build and branch unknown |
| “Experimental B43, mod enabled; save will not load” | Self-reported experimental case; not evidence of a B42 main-branch failure |
| “Main B42, save migrated from Experimental” | Main build named; save origin differs from a fresh main-branch test |
| Studio reproduces on B42 with a fresh save and no mods | Reproduced for those exact conditions, not for every branch and save |

These are static examples, not real reviews, live scrape results, or claims that a patch fixed an issue.
