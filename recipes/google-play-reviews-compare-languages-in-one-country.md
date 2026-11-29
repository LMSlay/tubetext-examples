# Compare Google Play reviews in two languages without changing country

If an English query returns only a few reviews for a multilingual market, do not report that result as the full market. Run a matched sample for each language you intend to study. This measures what the selected views returned, not the total number of reviews written in each language.

## A matched Belgium sample

The [TubeText input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema) accepts one Google Play language and one country per run. Start with this synthetic input; replace the package and date with your comparison target.

```json
{
  "apps": ["com.example.app"],
  "country": "be",
  "language": "nl",
  "sort": "newest",
  "startDate": "2026-11-01",
  "maxReviewsPerApp": 50,
  "starRatings": ["1", "2"],
  "onlyNew": false,
  "includeAppDetails": false,
  "aiInsights": false
}
```

For the second sample change only `language` to `fr`. Use the same collection window (record both retrieval times), keep raw exports separate, and label each with its requested country and language. Ask the same questions of both samples: how many eligible review rows did you actually receive, which complaint themes recur, and did either export reach the cap? A sample reaching 50 may have more rows available. The requested locale is not a verified language label for every row.

For this one-off check, keep `onlyNew` off in both inputs. It can stop at an earlier delivered review under newest sorting, and the public docs do not establish independent incremental state per locale. If both samples return the same sentence, identical text and dates still do not prove the rows are one source review. The [public output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) does not promise source review IDs; keep the samples separate unless stable IDs are verified for an exact union.

A [reported Belgium case](https://github.com/AsoBeast/asobeast/issues/969) illustrates why an English-only fallback is worth checking; it describes another provider and is not a benchmark of this Actor. Check the [current event prices](https://apify.com/tubetext/google-play-reviews-ai/pricing) before running. No Actor or live review export was used for this example.
