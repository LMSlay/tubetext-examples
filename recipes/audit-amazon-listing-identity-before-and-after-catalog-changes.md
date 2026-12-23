# Audit Amazon listing identity before and after catalog changes

When a supplier changes boxes, specifications or branding, a public listing comparison should preserve the difference between a changed page and a changed product. The question is not whether the old review count can be kept. It is whether the catalog correctly identifies the product customers will receive.

## Before the change

- Keep a seller-authorized master table with internal SKU, GTIN/UPC, product version, dimensions, pack count, brand, effective dates and evidence of the actual packaging. These are not inferred from a product title.
- Record the requested marketplace (Amazon domain), exact ASIN and capture time for each page. Save the original request and returned identity separately; an input that resolves to a different page is not a successful observation of the original ASIN.
- Keep approved old-to-new mappings separate from the page key. A mapping can connect a prior product to a successor for the audit; it does not make them the same product or authorize combining their ratings, inventory or orders.

Amazon's [seller detail page guidance](https://sellercentral.amazon.com/seller-forums/discussions/t/3d78dce2-6eac-4e9e-bdae-5b32d5fb2314) distinguishes corrections about the original item from new versions and major brand changes, which need new listings. A newer-version relationship may be available for appropriate cases. Follow the current rules for your actual seller/vendor account rather than assuming a public-page observation permits an identifier change. [GS1 guidance](https://support.gs1.org/support/solutions/articles/43000734072-i-ve-changed-a-product-a-little-bit-can-i-keep-using-its-gs1-gtin-) also requires evaluating changes to consumer-facing identity, legal requirements and supply-chain handling. Do not reuse identifiers merely to preserve reviews.

## After the change

The [TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) documents public fields such as ASIN, marketplace, title, brand, images and optional specification details. Use matching exact-page snapshots to spot visible differences, and use authorized catalog data for decisions. The output does not document dedicated UPC/GTIN, seller inventory or purchase-order records. A missing specification or failed fetch is not proof that nothing changed. The documented variant count is not a complete map of child SKUs.

Keep the review-count observation tied to its captured page, marketplace and date. [Amazon's 2026 review-sharing announcement](https://sellercentral.amazon.com/seller-forums/discussions/t/e182e093-6788-4d48-9526-7039ec8e0d54) describes narrower eligible variation sharing. A count change may have a scope or time explanation; do not add counts across related pages or interpret a changed count as migrated reviews, rank improvement or sales. Verify the actual account's accepted product identity, outstanding orders and inventory separately.

## Static check for a batch audit

This code uses invented identifiers and caller-side fields. `specValue` is a selected, unit-normalized value extracted from the public specification table, not a native Actor field. `approved` is a hypothetical mapping from the authorized master data, not a supplier or Amazon approval. A reported page difference is a manual review signal, not an instruction to perform a catalog write. There are no network requests or charges.

```js
// Toy caller-side records. requestedMarket/requestedAsin are from the request log.
const keyOK = r => r && r.marketplace === r.requestedMarket && r.asin === r.requestedAsin;
const knownText = x => typeof x === 'string' && x.trim().length > 0;
function check(before, after, approved) {
  if (!before || !after || before.status !== 'ok' || after.status !== 'ok') return 'missing-or-error';
  if (!keyOK(before) || !keyOK(after)) return 'identity-mismatch';
  if (before.marketplace !== after.marketplace) return 'different-market';
  if (before.asin !== after.asin) {
    return approved ? 'separate-linked-pages-review' : 'mapping-unconfirmed';
  }
  if (!before.hasDetails || !after.hasDetails ||
      !knownText(before.specValue) || !knownText(after.specValue) ||
      !knownText(before.brand) || !knownText(after.brand) ||
      !knownText(before.title) || !knownText(after.title)) return 'incomplete-fields';
  if (before.brand !== after.brand || before.specValue !== after.specValue) return 'material-field-difference-review';
  if (before.title !== after.title) return 'observed-title-edit-review';
  return 'compared-fields-match';
}
const old={requestedMarket:'amazon.com',marketplace:'amazon.com',requestedAsin:'EXAMPLE-A',
  asin:'EXAMPLE-A',status:'ok',hasDetails:true,specValue:'500 ml',brand:'Sample brand',title:'Bottle'};
const newer={...old,requestedAsin:'EXAMPLE-B',asin:'EXAMPLE-B',specValue:'750 ml'};
const cases=[
  [old,{...old,title:'Bottle, blue'},false,'observed-title-edit-review'],
  [old,{...old,specValue:'750 ml'},false,'material-field-difference-review'],
  [old,{...old,brand:'Other brand'},false,'material-field-difference-review'],
  [old,{...old,hasDetails:false},false,'incomplete-fields'],
  [old,{...old,status:'error'},false,'missing-or-error'],
  [old,{...newer,requestedAsin:'EXAMPLE-A'},false,'identity-mismatch'],
  [old,newer,false,'mapping-unconfirmed'],
  [old,newer,true,'separate-linked-pages-review'],
  [old,{...old,marketplace:'amazon.de',requestedMarket:'amazon.de'},false,'different-market'],
  [old,{...old,title:null},false,'incomplete-fields'],
  [old,{...old},false,'compared-fields-match']
];
for (const [a,b,approved,expected] of cases) {
 if(check(a,b,approved)!==expected) throw Error(expected);
}
console.log(cases.length);
```

Even the final result `compared-fields-match` means only the selected observable fields matched. Inspect the original and new packaging, GTIN assignment, actual seller/vendor account approvals, and receipt records before making a catalog transition. Never overwrite old history, merge variants or route orders from this comparison alone.

Product references: [input schema](https://apify.com/tubetext/amazon-product-search-scraper/input-schema), [output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema), and [current pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing). Optional details and starts may have separate charges. This is a static example, not an executed collection or confirmed seller integration.
