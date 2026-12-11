# Diagnose a $0 transcription log when audio was processed

A cost column can show zero because the provider charged nothing, because a display rounded a small value, or because your meter never parsed the billable quantity. Preserve the raw request evidence and check which state you have before setting a budget or reporting profit.

1. **Verify the billing unit.** Look up the exact provider, model and route. For example, [LiteLLM's cost map](https://docs.litellm.ai/docs/proxy/model_cost_map) distinguishes per-second models from token-based ones and documents a counter for requests priced at zero despite a non-zero rate. A request counter is a diagnostic signal, not an invoice.
2. **Keep provider usage separate from input length.** Clip duration can help estimate cost, but trimmed, split or retried requests can have different metered quantities. Only normalize a numeric string when that provider field and its unit are documented for the route. Don't infer seconds from an unlabelled field.
3. **Compare the exact requests with provider billing evidence.** Save request IDs along with model, unit and raw usage. One transcript can produce multiple provider requests. If you can't match a request or only have an account total, leave its cost unverified. Separate inference costs from Actor events and other platform charges.

| Synthetic value for a known seconds field | What to record |
| --- | --- |
| Absent, `null` or empty | Missing; don't substitute zero |
| `0` or documented numeric string `"0"` | Reported quantity zero; still check charges |
| Documented numeric string `"90.5"` | 90.5 seconds |
| `"90s"` or `-1` | Invalid for this field; review the parser |

Keep enough precision to distinguish a rounded display from a true zero. Mark recomputed figures as estimates until reconciled. These are synthetic values, not a specific provider invoice or measured TubeText cost.
