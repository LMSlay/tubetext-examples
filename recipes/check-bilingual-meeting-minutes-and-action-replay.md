# Verify bilingual meeting notes and action-item deduplication

A meeting summary can sound fluent while changing a technical term, attributing a task to the wrong speaker, or creating it twice on import. Start with a tiny invented transcript whose expected decisions and actions are unambiguous. Check the generated text separately from the application state.

## Synthetic PT-BR / EN fixture

These are fictional voices, and the sample has no personal or customer data. Give the transcript a stable meeting ID and a source revision. Keep the source utterance IDs and timestamps.

| ID / time | Voice | Spoken text |
| --- | --- | --- |
| u1 / 00:04 | Local | “O webhook devolveu HTTP 429. Vamos manter o retry com backoff.” |
| u2 / 00:10 | Remote | “I’ll add jitter to the retry policy by 17:00 UTC on January 12, 2027.” |
| u3 / 00:19 | Local | “Eu posso revisar depois, mas ainda não combinamos quem revisa.” |
| u4 / 00:25 | Remote | “Yes, the jitter change is mine. Leave the review owner unassigned.” |

Expected notes: the webhook returned **HTTP 429**; the discussion keeps retry with backoff; **Remote** owns adding jitter by **2027-01-12 17:00 UTC**, supported by u2 and u4. Reviewing has no agreed owner or deadline. Do not turn Local's suggestion into a commitment, infer a name from a role label, or silently change UTC. Notes may be written in the chosen output language, but keep technical tokens and the original quote available for verification.

## Verify notes, attribution and replay

1. **Terms and source evidence:** Check that the conclusion preserves HTTP 429, backoff and jitter. Follow the cited time back to the original utterance, not to a prose translation or the next speaker's cue. Run a same-content all-English control before attributing an error to language switching.
2. **Action scope:** Expect one confirmed jitter action with the original owner and due time. Ensure an unassigned review stays a suggestion or an explicitly unresolved task according to the target's rules. Repetition at u4 corroborates u2; it doesn't create a second action.
3. **Replay the same revision:** Import the exact same source into a disposable test record twice. Verify one resulting jitter task and unchanged provenance; don't compare only headings. For deterministic exports, compare stable fields separately from generated timestamps and ordering.
4. **Test a real edit separately:** In revision two, replace the due time in u2 with 18:00 UTC while retaining the same task. Check the target's intended update flow: it should show a revision or update that task, not silently preserve the old due time or create another task. Use a distinct source meeting with identical wording as the negative control so unrelated actions are not merged.

If the source transcript is already accurate, check the notes generation and import key before retranscribing. This sample does not connect to a meeting or transmit client data. TubeText can provide source transcript material for supported inputs; no minutes generation, external integration or duplicate-action prevention is implied.

[deixa #10](https://github.com/paulopierrondi/deixa/issues/10) requests synthetic bilingual fixtures for minutes and insight deduplication. It was open when checked. The example above is an independent checklist, not a contribution to that project or a native runtime test.
