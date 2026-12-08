# Compare Meta Ad Library spend ranges without inventing exact amounts

Meta's [Ad Library API reference](https://business-auth.facebook.com/ads/library/api) documents spend ranges and a currency field for ads about social issues, elections, or politics. These fields do not provide a general competitor-spend report. Even when both fields are present, a range cannot tell you the exact amount spent.

## Compare ranges only when the records are comparable

The table is synthetic. The dollar examples use two of Meta's published ranges, not actual advertisers or campaigns.

| Record | Reported band | Currency |
| --- | ---: | --- |
| A | 100–499 | USD |
| B | 100–499 | USD |
| C | 500–999 | USD |
| D | Not returned | Unknown |
| E | 100–499 | EUR |

For the same currency and comparable scope, C's lower bound is higher than A's and B's upper bounds. You can say C falls in a higher spend band. You cannot order A and B within their shared band or report their midpoint as an observed spend. D is unknown, not zero. E cannot be directly ranked against the USD records.

In an export, preserve the source field, currency, reported boundaries, scope and observation date. Keep open-ended bands open. If you are summarizing a reporting window, don't assume a lifetime band is spending just in that window. Avoid summing the same ad record across repeated snapshots. Where fields are absent or only some ads are covered, label the missing scope before making any aggregate claim.

[TubeText Meta Ad Library Video Ads](https://apify.com/tubetext/meta-ad-library-videos) is documented for collecting public creative information. Verify the export actually contains comparable spend-band fields before applying this check; no claim is made that the Actor supplies these API fields or a competitor's budget. Five pairwise comparisons were tested on the fictional rows only. No account, live ad export or Actor was run.
