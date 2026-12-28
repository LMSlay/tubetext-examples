# Reconcile pending Steam catalog items after a source outage

A completed import can leave incomplete rows when one upstream source fails. Later recovery of that source does not refresh every waiting item automatically. Keep the remaining work visible rather than marking a game as unrated.

A [December 28 developer issue](https://github.com/edwardlee23/buy-and-hold/issues/238) describes a local fake-network test in which a failed Steam source eventually recovered, but the application stopped making further requests after its waiting probes were exhausted. Names, review ratings and achievements remained unfilled. The issue is open; it is not evidence of a Valve production outage or a TubeText defect.

## Separate the catalog, the source, and the fetch attempt

Maintain a private working queue for the public data you are permitted to retrieve. Give each item a verified Steam AppID, intended review scope, source, latest attempted time and latest successful observation time. Keep the outcome of the latest attempt separately from the last valid value.

- **Pending or retry exhausted:** the data is still unknown or stale. The retry budget is not a data result.
- **Source temporarily unavailable:** do not turn a failed retrieval into a zero count. [HTTP Semantics, RFC 9110 §15.6.4](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.6.4) describes 503 as a service-unavailability response that can be temporary and may carry a suggested delay. Respect source rules, `Retry-After` when present, approved limits and the application's cost cap. Do not repeatedly hit an unavailable source.
- **New verified result:** update only the exact AppID, scope and fields actually returned. One successful response does not establish that other pending games were refreshed.
- **Confirmed empty:** only record a zero if the exact matching data response verifiably reports zero. Missing metadata, missing summary, or an incomplete page is not confirmation.

For owner-managed workflows, use a bounded, explicitly scheduled or manual reconciliation step after recovery; preserve the pending item list and last attempt reason. Stop safely when a cap or permission boundary is reached, rather than resetting retry budgets indefinitely. A new Actor run can incur charges. A person can review the remaining queue and the budget before authorizing further runs.

## Fictional handoff

Assume three games and two reporting sources. All observations are invented; no requests or new runs were executed.

| Item | Last valid result | Later event | Reconciliation |
|---|---|---|---|
| A / reviews | 200 reviews at 09:00 | 503 at 10:00; no subsequent successful result | Keep 200 as stale and mark pending |
| B / reviews | Unknown | A different game refreshed after the interruption | Keep unknown; B remains pending |
| C / reviews | Unknown | Exact matching response at 11:00 reports zero total | Verified zero; positivity percentage undefined |
| A / review summary | 200 reviews at 09:00 | Valid same-scope summary at 12:00 reports 204 | Replace summary and success timestamp for A only |
| A / achievements | Unknown | Review summary recovered | Still unknown; this is a separate source |

This table does not claim that the upstream service recovered for all users. Mark each field with its own provenance and leave unsupported fields out of aggregates. See the [last verified review summary checklist](preserve-steam-review-summary-through-missing-refresh.md) for timestamp and scope handling.

## Where the public review API fits

[Valve's IUserReviewsService documentation](https://partner.steamgames.com/doc/webapi/IUserReviewsService) distinguishes matching reviews and aggregate summary fields from an individual result page. The [TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) publishes separate review, game-summary and optional AI-insights outputs; current fields are in the [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema). Use the same AppID and scope to compare permitted public observations; a capped sample alone is not a new global summary.

The Actor does not repair another application's queue, retrieve a player's achievement history, guarantee recovery after an outage, or prove a runtime bug described in the issue. Inspect current pricing before use; review, summary, optional AI and start charges may apply.

This is a static downstream data-quality checklist, not a live failure reproduction, a patch or an Actor run.
