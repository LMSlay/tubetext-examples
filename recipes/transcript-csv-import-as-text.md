# Keep transcript text intact when importing a CSV into Excel

If a transcript ID such as `000123` loses its leading zeros or a spoken phrase like `03-04` becomes a date, check how the spreadsheet imported the file before requesting another transcript.

1. **Keep the original export.** [Apify datasets](https://docs.apify.com/storage/dataset) can be exported as JSON or CSV. Keep JSON as the reference copy when available. For an existing [YouTube Transcript Fast dataset](https://apify.com/tubetext/youtube-transcript-fast/output-schema), compare the transcript text and video identifier with the imported cells; there is no need to start another run for this check.
2. **Import rather than double-click.** In Excel, use [Data → From Text/CSV → Transform Data](https://support.microsoft.com/en-gb/excel/keeping-leading-zeros-and-large-numbers). Remove an automatically added type-conversion step if it already changed the values. Set identifiers and verbatim transcript columns to **Text** before loading. Keep a separate numeric offset column if you need to sort by playback time.
3. **Use a workbook for review.** Save the review copy as a workbook with text cells. Do not assume re-exporting that workbook to CSV preserves the cell types. CSV quoting delimits fields; it does not instruct a spreadsheet to treat a field as text. In particular, treat text from public sources as untrusted and do not open it as a spreadsheet that could evaluate formulas. See [OWASP's guidance on CSV formula interpretation](https://community.owasp.org/attacks/CSV_Injection).

| Fictional source value | What to check |
| --- | --- |
| Identifier `000123` | All six characters remain after import. |
| Spoken phrase `03-04` | The literal text remains, not a calendar date. |
| Start offset `7.25` | The separate seconds field can still sort numerically. |

If the JSON already has the wrong text, this is not an Excel fix. If the values are intact in the reference export and different only in the review copy, re-import the original rather than paying to generate it again.

The rows are illustrative; no Actor run or live spreadsheet test was performed for this guide.
