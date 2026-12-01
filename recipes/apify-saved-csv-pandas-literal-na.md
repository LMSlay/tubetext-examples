# Load a saved Apify CSV in pandas without turning literal “NA” into missing text

If you already exported the dataset, start with the file you have. The [Apify dataset export](https://docs.apify.com/storage/dataset) reads stored results; it does not tell you that an Actor needs to run again. Choose fields you actually need and keep the original JSON or JSONL where it represents distinctions that a flat CSV cannot retain.

## A three-row check you can run without a network

These are fictional, normalized columns, not a product-specific schema. The same ID appears in two different snapshots. One successful row has the literal text `NA`; another row was skipped and has no text.

```python
from io import StringIO
import pandas as pd

example = """source_id,observation,status,review_text
000123,day_1,ok,NA
000123,day_2,ok,"Works, with caveats"
000124,day_2,skipped,
"""

df = pd.read_csv(
    StringIO(example),
    dtype={"source_id": "string", "review_text": "string"},
    keep_default_na=False,
    na_values={"review_text": [""]},
)
assert df.loc[0, "source_id"] == "000123"
assert df.loc[0, "review_text"] == "NA"
assert pd.isna(df.loc[2, "review_text"])
assert len(df) == 3
assert df["source_id"].nunique() == 2
assert len(df[df["status"].eq("ok")]) == 2
```

[pandas documents](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html) that its default missing-value list includes strings such as `NA`. Turning the default list off and naming only the empty value in the right column preserves the difference. If your real export must distinguish an intentional empty string from a null, keep the original structured data or add an explicit status; this particular CSV rule treats empty review text as missing.

For your own file, replace `StringIO(example)` with your saved path, adapt the column names, and validate row and ID counts before grouping. Some Apify CSV exports have an UTF-8 byte-order mark; `encoding="utf-8-sig"` handles that encoding. Don't drop the second observation just because it shares the first ID. Don't blend skipped rows into the count of delivered review text.

This fixture was tested locally with pandas 2.2.3; it used no saved account data, network requests, access tokens, or Actor runs. Share only an authorized or synthetic fixture, not signed dataset URLs or notebook outputs that contain real records.
