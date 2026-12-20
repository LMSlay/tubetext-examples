# Keep coupon events out of shelf-price-drop alerts

A new coupon can lower a shopper's effective price without changing the shelf price. An out-of-stock listing can show a lower price without being purchasable. Keep each event separate rather than pushing every changed number into one “price dropped” alert.

1. **Lock the comparison key.** Keep retailer, market, currency, item, exact variant and pack size. Compare like with like, and preserve the source URL and observed time.
2. **Name the amount.** Keep shelf price, public sale price, coupon condition, buyer-specific effective total and availability in separate fields. A promo badge or code is evidence of an offer, not evidence that a particular buyer can use it. [Google's sale-price guidance](https://support.google.com/merchants/answer/6324471?hl=en) illustrates why an offer can require checkout conditions; the rule for each source can differ.
3. **Keep event history independent.** A price-only filter must not erase a simultaneous restock event. If an event is suppressed by its own rule, store the observation separately from the notification result. When copying a watch, confirm its variant, threshold, direction and destination before trusting a notification.
4. **Respect observation gaps.** If a code was not present on Monday and is visible on Wednesday, record when you first observed it, not an invented Tuesday start time. When a source fails, mark the observation unknown rather than emitting zero price.

| Static evidence | Correct event |
| --- | --- |
| Shelf price $40 unchanged; member code appears | Coupon advertised; shelf price unchanged |
| Same variant $40 to $35 with no code required | Observed shelf or public sale price drop; label the source basis |
| Lower advertised price and out of stock | Price observation; not a buyable deal |
| Variant moves from out of stock to in stock; price unchanged | Restock event only |
| Cheaper listing now selects a smaller pack | Not comparable; no drop alert |

[TubeText Taobao/Tmall Scraper](https://apify.com/tubetext/taobao-tmall-scraper) can provide a source observation for supported product inputs. The checks above are static guidance for a downstream workflow, not a built-in notifier, coupon eligibility test, or live Actor run.
