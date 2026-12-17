# Check split words and phrase timing across subtitle exports

If a caption says `long -term`, fixing the displayed text might not fix the editor's phrase search or cut markers. Check the words as delivered and the time range the phrase tool returns.

[The Rushes issue](https://github.com/jordanallenlewis/rushes/issues/369) describes one specific case: some English ASR tokens are pieces of the same written word, but a downstream join inserts a space. This synthetic example tests the handoff, not the ASR engine.

| Source pieces (seconds) | Approved display | Expected match |
| --- | --- | --- |
| `long` (1.20–1.42), `-term` (1.42–1.70) | `long-term` | 1.20–1.70 |
| `2` (3.00–3.11), `,000` (3.11–3.43) | `2,000` for this English clip | 3.00–3.43 |
| `pause` (5.00–5.25), `—` (5.25–5.40), `then` (5.40–5.75) | `pause — then` when the editor approved the pause and spacing | Keep the separate words; do not fuse them |

1. Confirm the intended spelling and number formatting against the recording and approved transcript. Apply a locale-specific correction, not a global space or punctuation replacement. A decimal, thousands separator, minus sign, and dialogue dash can each mean something different.
2. Open the SRT or VTT as text; compare the same cue in the transcript, review pack and any burned-in preview. A fix inside one export doesn't prove the other copies changed.
3. If a separate word-level phrase index exists, look up the corrected phrase, seek its returned start and play through its returned end. A match that lands only on the first piece is incomplete. Subtitle cue timestamps alone do not provide this word-level interval, and you do not need to shorten a full cue just to reflect a word-level correction.

Deliver the approved text and original cue timings unless the audio check calls for a timing change. This is a static QA example. A TubeText subtitle can be checked as caption text and timing, but it does not provide evidence that another editor has rebuilt its phrase index or fixed this behavior.
