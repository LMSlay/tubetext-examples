# Archive transcript versions in Airtable without overwriting earlier exports

An unchanged retry and a new edit of an episode are different. The [Apify Airtable integration](https://docs.apify.com/integrations/airtable) documents that `Append` keeps existing records and can skip matches using a unique mapped source field. It does not update matching rows. `Override` deletes existing records before importing, so don't use it for a transcript archive or to fix a duplicate.

1. Start from the exact finished run's dataset. Inspect each record for usable text and a stable source ID. Don't substitute the latest dataset if a manual run, retry, or another editor's job could have finished since then.
2. In your own preparation step, build a version key from the source ID, audio revision, and language (plus any other distinction your archive must preserve). Use an unambiguous combination such as a serialized array; don't assume the importer can concatenate fields itself. Map that precomputed dataset field as the unique ID. For missing or ambiguous revision metadata, verify the source rather than guessing that an export is new.
3. Keep mutable reviewer notes separate from the immutable export record, or link them deliberately to a specific version. Append skip does not update notes or replace text. If two imports may race, verify what your deployment guarantees before treating a skip check as a uniqueness constraint.

| Fictional incoming record | Expected archive decision |
| --- | --- |
| Episode 17, edit 1, English, first delivery | Add. |
| Episode 17, edit 1, English, retry | Skip the matching version. |
| Episode 17, edit 2, English | Add as a new version. |
| Episode 17, edit 2, Spanish | Add the language as a separate version. |

[TubeText Podcast & Video](https://apify.com/tubetext/any-video-podcast-transcript) provides transcript results for supported authorized links. The example version key is your archive's field, not a field the Actor promises to supply. The [Airtable import Actor's fees](https://apify.com/apify/airtable-apify-airtable/pricing) and authorization are separate. No Airtable account, dataset, or paid Actor run was used in this static example.
