# Compare video hooks with attributed ad results

An ad transcript can help classify a hook. It cannot tell you which campaign ran that cut, what it cost, or how many conversions the platform credited to it. Join those facts to the exact creative ID in the buyer's authorized campaign export.

1. Record the exact cut, language and time range reviewed. Use the creative ID, not its filename or a guessed meaning of its prefix. Keep unmatched and ambiguous IDs visible.
2. Group rows only when campaign stage, conversion definition, attribution window, currency and period are comparable. Confirm the mapping from an ad to its creative before joining. If several ads share a creative, keep their distinct delivery rows and deduplicate repeated exports of the same rows.
3. Sum spend and sum attributed conversions within each group, then divide. Do not average per-ad cost per acquisition (CPA). With zero attributed conversions, report spend and zero conversions, not zero CPA.
4. Show unmatched spend and exclusions separately. An association is not causal uplift; delivery, audience and bids can differ across groups.

**Synthetic example:** Two ads with the same observed hook spend $20 and $80 and receive 4 and 1 attributed conversions. Group CPA is $100 / 5 = $20, not ($5 + $80) / 2. Another $10 ad with no known creative ID stays in an unmatched bucket rather than boosting another group's spend. If two extracts contain the same ad-day row, count it once.

This is a static measurement worksheet, not a TubeText campaign integration or an ad performance claim. [Motion's first-party comparative-analysis demo](https://motionapp.com/library/talk/uncover-creative-trends/) illustrates grouping by creative attributes and narrowing the campaign scope.
