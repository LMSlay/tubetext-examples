# Reconcile a feed ad that did not appear in a Meta Ad Library search

An ad shown in one feed and a blank keyword result are observations from different surfaces. Save them as separate records until you can match the ad, rather than treating the blank search as proof it never ran.

1. For the feed observation, save the timestamp, advertiser Page, visible creative and destination, and a stable ad identifier if one is available. Strip personal account information and tracking parameters from any evidence shared with teammates.
2. In a separately timestamped lookup, match the advertiser Page and relevant country/category scope, then check for an exact [archived ad identifier](https://developers.facebook.com/docs/marketing-api/reference/archived-ad/?locale=en_US). Record which filters and result limits you used. Search terms in the ad copy alone are not an identifier.
3. Mark **same ad** when exact identifiers match; **possible match** when only the Page/creative/destination agrees; **not observed in this query** when no usable match appears. Changing filters or adding pages is a new lookup, not proof the initial observation was false.

**Fictional example:** At 10:00 a feed shows an ad from Brand A. The phrase search at 10:20 returns none. A later Page lookup shows ads using the same image but different destination pages. Without a matching ad ID, report possible relatives, not confirmation you found the same ad. Do not infer a targeted audience, impression total, or campaign status from the discrepancy.

The [TubeText Meta Ad Library Actor](https://apify.com/tubetext/meta-ad-library-videos) supports public library research. It does not read an individual feed or prove that one search is complete. This is a static reconciliation checklist, not a live crawl.
