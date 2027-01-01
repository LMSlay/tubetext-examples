# Separate Google Ads store visit cost from store sales CPA

When a creative report includes both online and offline actions, the cheapest modeled shop visit is not necessarily the cheapest modeled purchase. Before ranking videos or campaigns, compare the same outcome and cost basis.

## Definitions and reporting boundaries

Google's [store visits reporting documentation](https://support.google.com/google-ads/answer/7539213) explains which interactions qualify for the visit-cost and visit-rate calculations. Costs from interactions outside that eligible population are excluded from the platform's store-visit cost metric. The visit count is modeled and associated with the original ad interaction date; recent counts may change or be temporarily absent during reporting delay.

[Store sales measurement](https://support.google.com/google-ads/answer/9994849) estimates in-store purchase count and value from multiple data sources. The [store sales report](https://support.google.com/google-ads/answer/10018755) separates those sales metrics and documents a shared conversion window with store visits. These reports are not a transaction ledger. View-through inclusion and available columns vary with report options and campaign types.

Google's [store-sales bidding guidance](https://support.google.com/google-ads/answer/10980636) distinguishes the two offline optimization goals: store visits and store sales cannot both be selected as campaign/account goals at once. Their reporting, optimization scope and business value are separate questions.

## Fictional campaign comparison

Assume two mature, comparable reporting periods with measured eligible interactions, the same attribution settings and campaign-grain modeled counts and values. Both campaigns are hypothetical; no real ad data is shown.

| Input or derived metric | Campaign A | Campaign B |
|---|---:|---:|
| Total observed ad spend | $1,000 | $1,000 |
| Spend on visit-eligible interactions (assumed known for fixture) | $600 | $900 |
| Modeled store visits | 60 | 45 |
| Modeled store sales | 6 | 15 |
| Modeled store sales value | $300 | $750 |
| Visit-eligible spend / visits | $10.00 | $20.00 |
| Total spend / modeled visits (distinct blended measure) | $16.67 | $22.22 |
| Total spend / modeled store sales (distinct blended measure) | $166.67 | $66.67 |
| Modeled sales value / total spend | 0.30x | 0.75x |
| Illustrative mixed count, visits + sales | 66 | 60 |
| Invalid blended "purchase CPA" using mixed count | $15.15 | $16.67 |

A wins on cost per visit. B wins on total spend per modeled store sale and modeled sale value per spend. The mixed denominator falsely suggests A has a better purchase CPA because it counts visits as purchases. It can also double-count stages in one customer's journey.

The rates using total spend above are intentionally labeled blended worksheet ratios, not a claim to reproduce every Google predefined metric's eligibility and filters. Keep the original platform metric with its definition. If the eligible spend is unavailable, do not reconstruct it from total cost or claim the platform's visit metric is wrong.

The model's sales value is not recognized net revenue, profit, or the amount in a bank account. For a real economics decision, separately reconcile authorized transaction and cost records at an appropriate aggregate grain; attributed purchases are not proof of incremental causal sales.

## Audit before ranking

- [ ] Choose the outcome: store visits, purchases, online sales, or another specific action.
- [ ] Preserve account, campaign and time filters and the actual report grain.
- [ ] Separate report date from visit/purchase date and retrieval date.
- [ ] Check account/network eligibility and location reporting.
- [ ] Record the conversion window and compare equal-maturity cohorts.
- [ ] Treat unsupported or delayed columns as unknown, not automatically zero.
- [ ] Preserve the eligible interaction population for platform visit metrics.
- [ ] Label any total-spend ratio as a different metric.
- [ ] Segment store visits and store sales rather than summing both as customers.
- [ ] Preserve click/view-through and inclusion settings consistently.
- [ ] Record whether monetary values are fixed assumptions or modeled dynamic values.
- [ ] Record offline goal and bidding configuration separately from reporting.
- [ ] Check for overlapping manager/client reporting before adding accounts.
- [ ] Do not divide by zero; report a cost ratio as undefined when evidence is missing.
- [ ] Validate actual payment, margin and attribution separately before declaring a creative profitable.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) provides creative-side observations from supported authorized video inputs. It is not an advertiser-account metrics exporter, visit-modeling or sales-ledger tool. Join observed creative features only to matching authorized performance rows; do not allocate campaign-level store sales to a particular clip without verified creative attribution. This static arithmetic example does not contain an Actor run, real campaign, conversion, or sale.
