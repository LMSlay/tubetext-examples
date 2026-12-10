# Count transcript records in CSV without splitting multiline captions

A transcript field can span several physical lines inside quotes. Counting newlines or calling `splitlines()` and treating each line as a row can report false extra videos. Commas and quotes inside text cause similar problems if you split on commas. [RFC 4180's CSV format description](https://www.rfc-editor.org/rfc/rfc4180#section-2) covers all three cases.

### Two records, four physical lines

This example is synthetic; the two columns are normalized, not assumed to be an Actor's output schema.

```python
import csv
import io

saved = (
    'video_id,transcript\r\n'
    '000123,"First line, with a comma\r\n'
    'Second line with ""quoted speech"""\r\n'
    '000124,"One line"\r\n'
)
physical_lines = len(saved.splitlines())
rows = list(csv.DictReader(io.StringIO(saved, newline=""), strict=True))

assert physical_lines == 4
assert len(rows) == 2
assert [r["video_id"] for r in rows] == ["000123", "000124"]
assert rows[0]["transcript"] == 'First line, with a comma\r\nSecond line with "quoted speech"'
assert all(None not in r and all(v is not None for v in r.values()) for r in rows)
```

Use `open(path, encoding="utf-8-sig", newline="")` for a saved UTF-8 export that may have a BOM. Check the headers you're actually importing and keep IDs as strings. A successfully read CSV record isn't necessarily a distinct delivered video: some exports contain one item per cue, duplicate observations or status-only rows. Count distinct source IDs and successful records separately.

If data was cut off mid-quote, stop and verify the original export instead of repairing the row with guessed text. If a file ended cleanly between two complete records, parsing alone cannot prove completeness. Reconcile against an expected export count or source IDs with the same filters. [Python CSV documentation](https://docs.python.org/3/library/csv.html#csv.reader) notes that physical lines read may differ from records returned.

This check uses a local fixture and does not require credentials, a new download, or an Actor run. For literal `NA` or spreadsheet type conversion, see [the complementary pandas import example](apify-saved-csv-pandas-literal-na.md).
