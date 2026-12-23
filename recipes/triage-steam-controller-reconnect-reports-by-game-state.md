# Turn Steam controller complaints into a reconnect test matrix

A controller complaint is much more useful when it says **when** input stopped working. A pad that never works, a pad connected after launch, and a pad that stops working after sleep are different test cases. Counting them under one "controller support" label loses that distinction.

A real historical [Steam discussion about CONTROL Resonant](https://steamcommunity.com/app/3669870/discussions/0/589564796296353583/) illustrates the distinction: players described both connecting after startup and reconnecting after inactivity. Later replies report an update fixing their issue. That is a historical anecdote, not proof of a current defect or universal resolution. The [developer's current known-issues notice](https://steamcommunity.com/app/3669870/discussions/0/589564502875438323/) is a separate, versioned source.

## Collect review evidence

1. Use the exact Steam app ID of the game you intend to examine.
2. With [TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper), export a bounded recent review sample; include both recommendations and non-recommendations so you do not omit positive reviews that mention a workaround.
3. Retain `gameId`, `text`, `language`, `createdAt`, and `recommended` from successful review rows. Keep your sample's filter and collection date.
4. Manually classify explicitly stated circumstances. Do not infer an OS, controller model, game build, or Steam Input setting from a game's store badges, review language, or hours played.

See the [published input](https://apify.com/tubetext/steam-reviews-scraper/input-schema) and [output](https://apify.com/tubetext/steam-reviews-scraper/output-schema) schemas. The optional report is a bounded summary, not hardware telemetry. The Actor exports store reviews, not the linked discussion or developer's internal QA. The public output schema does not promise a per-review hardware configuration or build identifier.

## Worked example (fictional rows)

All statements below are invented for illustration; no game or Actor was run.

| Evidence | Observed timing | Symptom | Device | QA case |
|---|---|---|---|---|
| A: Xbox pad works if connected before starting; turning on at the title screen does nothing | after launch | no input | Xbox pad | launch then connect at title |
| B: after the wireless pad sleeps, waking it still works in Steam but not the running game | reconnect after sleep | game no input | unspecified wireless pad | sleep, reconnect without restarting |
| C: pad fails even when connected before booting | before launch | no input | unspecified | connected at boot |
| D: controller is awful | unknown | unspecified | unknown | ask for details; don't assign a specific repro |
| E: after sleep the pad triggers both keyboard shortcuts and controller actions | reconnect after sleep | mixed input | unspecified | sleep then check action routing |

A and B are both reconnect-related, but they are different sequences. B and E share timing, not expected behavior. D is a review observation, not a tested configuration.

## Handoff to QA

For each candidate scenario, record the game build, OS, physical controller and connection type, whether Steam Input is active, screen or gameplay stage, exact sequence, expectation, and actual result. Leave unreported fields unknown. Test with a supported device in an authorized QA environment, mark pass/fail only after a recorded run, and repeat on the changed build before closing the case.

Valve's [Steam Input developer guidance](https://partner.steamgames.com/doc/features/steam_controller/getting_started_for_devs) explains input configuration and controller integration; [hardware compatibility review](https://partner.steamgames.com/doc/steamhardware/compat) is its own testing process. A store review is not a compatibility certification.

Report counts as *sample rows mentioning a scenario*, not distinct affected players, failure rates, or number of confirmed bugs. A developer acknowledgement or patch announcement is not a successful retest. Do not solicit incentivized reviews or edit anyone's feedback. This workflow is for organizing already-published review evidence and separately verifying it in QA.
