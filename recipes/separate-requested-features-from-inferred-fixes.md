# Separate requested app features from inferred fixes

A complaint can be actionable without containing a feature request. Preserve the original evidence and make it clear who proposed the fix.

| Synthetic review | Category | What to send to the product team |
| --- | --- | --- |
| “Please add CSV export for saved reports.” | Explicit request | Request for CSV export on saved reports |
| “I have to copy each saved report by hand.” | Problem stated; possible implied need | Manual copying is the evidence; export is an analyst suggestion |
| “After update, opening reports crashes.” | Defect report | Reproduction context and observed version, if known; don't count as a feature request |
| “Nice app.” | No actionable request | Keep for coverage, not in feature-demand totals |

Store the native or verified scoped review key, app/store, observed rating/date, original text, and the exact supporting span. Keep suggested solutions, evidence confidence and adjudication in separate fields. A review can describe a bug and request an enhancement; count each review once per category and disclose that totals can overlap.

If evaluating an automated classifier, use fresh reviews from apps outside the training sample and report precision and recall for explicit versus inferred separately. Keep low-confidence items for review rather than turning them into user quotes. The excerpted cases here are invented; no private reviewer data is needed to test the workflow.

[The REV4RE study](https://www.mdpi.com/2076-3417/16/16/7997) distinguishes explicit, implicit and irrelevant app reviews. Its results are not a performance claim for this worksheet or a TubeText classifier.
