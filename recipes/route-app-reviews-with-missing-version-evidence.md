# Route app reviews without guessing the app version

A review posted after a release isn't necessarily about that release. A customer might still be running an older build, or the storefront might not provide the version at all. Send the bug to QA even if its version is unknown; keep it out of a chart of affected versions until there is evidence.

| Review evidence (synthetic) | Triage destination | Release attribution |
| --- | --- | --- |
| Crash on launch; store reports version 4.8 | QA | Store-reported 4.8; reproduction still pending |
| Same crash; posted on release day; version absent | QA, in the unknown-version group | Unknown, not the latest release |
| Review text says “after the update”; support checked a diagnostic showing 4.7 | QA | 4.7 from support diagnostic; keep source and verification date |
| Request for landscape mode; no version | Product backlog | No affected release inferred |
| Review page times out | Data ingestion | Coverage unknown; do not report zero complaints |

Keep the review date, collection time, version and source as separate fields. Keep the app and storefront identifiers with the review. If someone later attaches a verified version, update that same record; it should not become a second complaint. If verified sources disagree, flag the conflict rather than letting the latest write win.

For a release report, show the count with a known version, the unknown-version count, and whether the collection was complete for the selected window. Store-reported version is routing evidence, not proof that a release caused the issue.

This is a static acceptance example, not a live collection result or API schema. See [AppFollow's review filter documentation](https://support.appfollow.io/hc/en-us/articles/360020978758-Filter-and-Sort-Reviews) for an example of why the version field can be unavailable.
