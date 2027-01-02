# Separate Amazon image candidates from rendered wishlist images

A product-link importer can return a title and a price while leaving the thumbnail blank. That does not mean the product has disappeared, and adding a gallery field does not guarantee an image will render.

## Keep three separate states

The [TubeText Amazon Product Search output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents an optional `image` for the main picture, optional `images` for detail-page pictures, `hasDetails`, `asin`, marketplace, and row status. The [product README](https://apify.com/tubetext/amazon-product-search-scraper) supports direct ASIN/product-link inputs and optional detail retrieval. Product, detail and start charges can apply; check the current Pricing tab before requesting enrichment.

For a wishlist or product comparison app, track these independently:

1. **Product observation:** a successful row with the requested ASIN and marketplace, plus available title and price.
2. **Image candidates:** a matching row's nonempty main and detail image references, deduplicated without dropping the main reference just because the gallery is empty. No details requested and details requested but empty are different states.
3. **Displayed image:** a permitted candidate that actually loads for the intended client. A URL in JSON is not a successful display. [HTML image behavior](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img) and [intrinsic image width](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/naturalWidth) explain why missing/failed image resources need separate handling. Use a local placeholder and meaningful alternative text when no permitted working image is available.

## Fictional regression table

The letters below are fictional product keys (not actual ASINs); the named references stand for hypothetical image URLs. Nothing is downloaded.

| Requested key | Returned status | Main image | Details requested/available | Detail gallery | Candidate references |
|---|---|---|---|---|---|
| A, US | ok | main-a | no/no | null | main-a |
| B, US | ok | main-b | yes/yes | [] | main-b |
| C, US | ok | null | yes/yes | detail-c, detail-c | detail-c |
| D, US | ok | null | no/no | null | none |
| E, US | error | null | unknown/no | null | none; retain failure |
| F, US | ok but returned UK | main-f | yes/yes | detail-f | reject for US import |

Among five US rows with matching keys, four have an ok status, but only three have image candidates. No rendering check has been performed. For F, a different market must not silently replace the requested product record. The same rule applies to a parent ASIN or sibling variant: don't use an unrelated image to make a dashboard look complete.

If the A image fails to load, the title and price can remain visible with a placeholder; its candidate is still recorded as observed, not verified to render. If a later detail query for B fails or returns an empty gallery, retain an earlier candidate with its original observation time and stale flag when the reuse is permitted. Do not make the missing fields look freshly verified.

## Decide what to enrich

- Record source, ASIN, country, observation time, row status, whether detail retrieval was requested, whether details were delivered, and nullable candidate references. The rendering outcome belongs to the consuming app.
- Enrich only matching records with missing required fields within an explicit budget; do not blindly repeat all completed queries. A failure is not a zero-price offer or proof of nonexistence.
- Verify the actual variant, image-use permission and marketplace rules before embedding or republishing pictures; use your own assets or authorized imagery where required. Do not work around blocked image access, fetch private wishlist contents, or assume a URL grants redistribution rights.
- Measure product-match rate, image-candidate coverage and permitted rendering success with distinct denominators. Count duplicate references only once. Keep errors available for diagnosis.

This is an educational static example, not an Actor run, a tested image provider, a private wishlist import, or a promise of working images for any ASIN. No product or account setting was modified.
