# Decode Play Console review CSVs without losing replies or non-English text

[Google Play's monthly report guide](https://support.google.com/googleplay/android-developer/answer/6135870) describes UTF-16 exports and separate optional developer reply text and timestamp fields. Decode the file before interpreting blanks; a mangled import is not evidence that replies disappeared.

| Fictional record | Correct interpretation |
| --- | --- |
| Review text is “Se cierra al abrir, después de actualizar”; reply is “修复已上线” | Parse commas as CSV delimiters only outside quoted fields. Retain both Unicode strings exactly as received. |
| Reply time and reply text are both empty | The report has no reply evidence for that row; do not infer a response time. |
| Reply text present, reply time empty | Preserve the text and mark timing unknown. |

Keep the original export private. If the CSV has a byte-order mark, use its UTF-16 byte order; otherwise verify the encoding rather than accepting replacement characters. Parse with a CSV reader that handles quotation, then write UTF-8 for tools that require it. Validate row count, field names and a few accented or non-Latin values before aggregation. Keep UTC timestamps distinct from display dates. The export may already normalize whitespace, so recoding cannot restore original line breaks.

For your own app, start with Play Console. The [TubeText Google Play Reviews Actor](https://apify.com/tubetext/google-play-reviews-ai) is for public Android review samples, not private Console exports or a guarantee of identical fields. Check [pricing](https://apify.com/tubetext/google-play-reviews-ai/pricing) before running it. TubeText Labs maintains the Actor. Fictional examples only; no customer data or Actor run.
