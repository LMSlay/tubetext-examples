# Verify product-review migration before publishing imported reviews

A CSV import can report success even if a review was attached to the wrong product or published under the wrong moderation state. [Endora #2671](https://github.com/endora-commerce/endora-commerce/issues/2671) illustrates the migration requirement: carry the original date, language, channel and moderation state along with each review.

## Reconcile a dry-run export

1. Freeze an authorized merchant export. Keep its original review ID, source product reference, SKU, channel, timestamp, language, rating, text and moderation state when those fields are available. Do not use a competitor's public reviews as your store's import data.
2. Map the source product reference to one destination product using the original source identity and channel. A SKU can be reused. Hold ambiguous or unmapped rows with a reason rather than choosing the first match.
3. Keep original review time separate from import time. If the destination cannot preserve moderation or provenance, stop affected rows before publishing. For example, [Judge.me's template documentation](https://judge.me/help/en/articles/8415368-importing-reviews-in-the-judge-me-format) states that imported rows publish by default and that a template import is not verified-purchase evidence.
4. Reconcile the frozen count with accepted and held rows. Rerun the fixture without writing to production to check that the same source review is not queued twice. After an authorized small import, read back the product association, date, moderation and displayed verification label before expanding.

## Synthetic acceptance cases

| Source row | Expected outcome |
| --- | --- |
| SKU resolves to one matching product in the right channel | Ready for review, with original timestamp preserved. |
| SKU resolves to two products | Hold; require an exact product mapping. |
| Hidden review; importer would publish it | Hold; don't silently change its visibility. |
| No verified-purchase evidence | Do not add the badge. |
| Same source review ID appears again | Reconcile or deduplicate; don't create a second review. |

These are fictional checks, not an importer or a live store test. Public review exports can inform research; they do not establish permission to republish reviews, the merchant's moderation decisions or who bought the product.
