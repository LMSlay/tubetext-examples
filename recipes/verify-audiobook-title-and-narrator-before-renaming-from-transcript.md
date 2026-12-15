# Verify audiobook title and narrator before renaming from a transcript

Spoken opening credits are a useful clue, but a transcript can merge a title, an author, a narrator and a publisher into one phrase. Before building a folder name from it, confirm which words belong to each field on the exact recording.

1. **Keep the original evidence.** Save the existing path, the raw opening transcript and any available timestamp. Do not rewrite the evidence to make a proposed name look cleaner.
2. **Identify the edition independently.** Use authorized edition metadata, such as the publisher’s listing, a catalogue identifier or the recording’s reviewed metadata. Check language, abridgment and narrator where they distinguish editions. A text edition or another recording of the same book is not a match.
3. **Verify the title and performers separately.** Look for a role boundary in the spoken credits, then compare each proposed field to the independent metadata. Colons and initials can be legitimate, and there can be multiple credited narrators. Do not trim at every punctuation mark or carry publisher credits into the narrator field. Hold conflicting candidates rather than guessing.
4. **Preview the proposed destination.** Show the old and proposed paths and check that the destination is unique. An output preview is not a rename. If the title, edition, narrator or destination is unresolved, keep the current path and flag the item for review.

| Evidence | Decision |
| --- | --- |
| Confirmed edition, title and narrator; destination is unique | Ready for a separately authorized rename review. |
| Same title but different narrator or abridgment | Check edition before trusting either field. |
| Transcript merges credits and independent metadata is missing | Hold; punctuation alone cannot resolve it. |
| Both fields are verified but destination already exists | Hold and reconcile; do not overwrite. |

**Example:** A fictional opening mentions “Winter Harbor: The Return, written by N. L. Roe, read by Dana Lin and Morgan Lee, a Rain House production.” If the independent recording metadata confirms those credits, preserve the subtitle in the book title and both performers in the narrator field. Do not use the imprint as part of the names.

[library-manager issue #319](https://github.com/deucebucket/library-manager/issues/319) reports extra spoken words entering inferred title and narrator fields and then proposed folder names. It does not establish the failure’s underlying cause. The checklist was exercised against 12 synthetic decisions; no audiobook was fetched, no files were renamed, and no tool behavior was reproduced.
