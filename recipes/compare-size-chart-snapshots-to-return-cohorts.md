# Compare size-chart snapshots with return cohorts

If returns go up after a size chart changes, first check which buyers could have seen which chart, and whether both groups had the same time to return an item. Today's listing does not tell you what last month's customers saw.

1. Save dated chart snapshots by storefront, locale and exact variant mapping. Record which order cohort is known to have used each chart. If the chart changed during the cohort or cached views may differ, mark exposure unknown rather than guessing.
2. Use the merchant's own shipped-unit and returned-unit records. Use eligible shipped units as the denominator and count only returned units from those same purchases within a stated observation window. Choose whether to include exchanges and cancelations before looking at the numbers.
3. Compare variants within the same market and observation rule. Keep fit-related returns separate from defects, delivery issues and unknown reasons. Public reviews may explain what to investigate but do not supply a return-rate numerator or denominator.

| Synthetic cohort | Eligible units shipped | Fit-related returns within 30 days | What to report |
| --- | ---: | ---: | --- |
| Chart A, size M, US | 100 | 12 | 12% |
| Chart B, size M, US | 50 | 4 | 8% if the full 30 days elapsed |
| Chart B, other market | 40 | 1 after 7 days | Not comparable yet |
| Mapping or chart unknown | 10 | 2 | Keep separate, not attributed to either chart |

A move from 12% to 8% is four percentage points, not proof the chart caused the difference. Check campaign mix, actual garment changes, stock availability and cohort size. Do not publish order IDs or buyer details in a shared worksheet.

This is a static example, not a marketplace return estimate or a TubeText output schema. [Loop's DUER case](https://www.loopreturns.com/case-studies/case-study-loop-duer/) describes using merchant return reasons to inform sizing recommendations.
