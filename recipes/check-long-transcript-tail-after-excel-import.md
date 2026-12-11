# Check that long transcripts still have their ending after Excel import

An export that opens normally can still have text missing. First compare the last sentence in the spreadsheet with the original transcript, rather than transcribing again.

- [Excel](https://support.microsoft.com/en-us/excel/excel-specifications-and-limits) allows 32,767 characters and 253 line feeds in one cell. This is a worksheet limit, not a limit on your CSV or TXT file. [Power BI](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-data-types) documents a practical text limit of about 32,000 Unicode characters in its model.
- Keep the full original TXT, SRT or JSON separately. In the workbook, use rows with video ID, language, output version and part number. If [TubeText already returned timed chunks](https://apify.com/tubetext/youtube-transcript-fast/output-schema), retain their timestamps; don't invent them if you only have text. Use a conservative part size and check the imported result, especially for multilingual text and newlines.
- Sort parts by their numeric order. Compare the first and last part to the source and reassemble outside a cell to check completeness. Avoid sharing API tokens or signed URLs; keep private originals behind normal access controls.

## Offline check

This fictional ASCII example models a cutoff and verifies that two parts preserve the ending. It doesn't claim a particular Excel importer clips rather than rejecting input; it doesn't run Excel or Power BI.

```js
const tail = "Final sentence";
const original = "x".repeat(40000) + tail;
const clippedModel = original.slice(0, 32767);
const rows = [
  { part: 1, text: original.slice(0, 20000) },
  { part: 2, text: original.slice(20000) },
];
const joined = rows.map(row => row.text).join("");
if (original.length !== 40014 || clippedModel.endsWith(tail)) throw Error("Bad fixture");
if (rows.some(row => row.text.length > 25000) || joined !== original) throw Error("Lost text");
```
