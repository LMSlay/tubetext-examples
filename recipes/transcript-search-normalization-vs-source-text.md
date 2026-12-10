# Make transcript search find full-width text without rewriting quotes

A search for `API` can miss a caption written as `ＡＰＩ`. That's a search matching problem, not necessarily a bad transcript. Keep the original cue text and use a separate normalized value for retrieval.

[Unicode Standard Annex #15](https://www.unicode.org/reports/tr15/) distinguishes canonical normalization (such as NFC, useful for composed versus decomposed accents) from compatibility normalization (such as NFKC, which also folds full-width Latin characters). Choose the matching behavior you want; compatibility folding can also collapse distinctions you may want to keep in product names, formulas, or identifiers.

## Keep the search text separate from the evidence

1. Store the original cue ID, time range and text. Compute a search value from that text, using the same normalization for the incoming query.
2. Return the original cue and timestamps for evidence. Don't copy character positions from the normalized string onto the unmodified cue. Some forms expand or contract. If you cannot map the original span safely, highlight the whole cue instead.
3. Check a negative control. Normalization isn't translation, and it doesn't establish that visually similar letters in different scripts or unrelated names are equivalent.

For example, at 00:12 a cue reads `対応するＡＰＩは次です`. NFKC lets an `API` query match; the quote displayed to a reader still contains `ＡＰＩ`. A separate cue with the ligature `ﬁ` illustrates why positions aren't interchangeable: compatibility normalization can expand it to two characters. These are synthetic fixtures, not measured behavior for a particular search service or Actor.
