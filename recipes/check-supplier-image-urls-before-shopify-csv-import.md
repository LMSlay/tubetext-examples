# Check supplier image URLs before Shopify product CSV import

A product row with an image URL is not proof that the image is public, usable, licensed, or associated with the correct variant. A completed CSV import can still omit expected media.

A [December 2026 supplier CSV discussion](https://www.reddit.com/r/shopify_geeks/comments/1yq8syr/built_a_free_tool_that_cleans_messy_supplier/) describes manual spreadsheet cleanup and asks about supplier-specific edge cases. A contributor flags repeated media URLs in variant rows and links that require a login or redirect. The thread does not establish a successful fix or the frequency of these failures.

## Separate the product, image and variant

Keep source product ID and marketplace, supplier SKU, exact option values, intended storefront product handle and variant identity, image reference, usage rights, and an observation timestamp as separate fields. A collection of product images is not a mapping from each picture to a color or size.

For source images you own or are authorized to reuse, confirm that the URL opens the image itself rather than an HTML preview or a login screen. Verify allowed access, response type, decodability, dimensions and expected image content. Do not circumvent access restrictions, expose signed URLs, or make private supplier files public just to get a CSV import working.

[Shopify's CSV guidance](https://help.shopify.com/en/manual/products/import-export/using-csv) distinguishes product image and variant image columns and describes Shopify copying images during import. Use the current export template for your own store rather than guessing headers or blindly putting the same product image on every variant.

## Synthetic preflight examples

The following are fictional observations, not tested URLs.

| Source reference | Observed result | Staging decision |
|---|---|---|
| photo-a.jpg | HTTP 200, supported image type, decoded, rights confirmed, exact product match | Eligible for staged review; not proof of Shopify acceptance |
| photo-b.jpg | HTTP 200, HTML sign-in or preview page | Not a direct image |
| photo-c.jpg | HTTP 403 | Inaccessible; request a permitted source, do not bypass |
| photo-d.jpg | HTTP 200 but no decodable image | Reject until corrected |
| variant-e | Image collection belongs to product, exact color mapping missing | Variant assignment unknown |
| photo-f.jpg | No authorization to reuse | Do not import |

A missing image is an unresolved field, not permission to clear existing photos. Deduplicate only within the intended product gallery using confirmed identity; preserve that same approved image where it intentionally belongs to several variants. Do not merge across products just because filenames are similar.

## Reconcile the import, not just its status

1. Preserve the original supplier file and a store export backup. For an intended media update, preserve exact variant names/values and existing image associations.
2. Stage only authorized assets and mapping rows. For files that require credentials, obtain an authorized downloadable file or a permitted upload route from the supplier.
3. On a controlled draft import, compare intended versus actual product and variant images, main-image selection, image content and position.
4. If media is missing, distinguish a skipped URL from a missing source or incorrect variant mapping. Avoid rerunning a full overwrite simply to fix one picture.

Shopify's [adding media help](https://help.shopify.com/en/manual/products/product-media/add-media) describes direct file URL requirements and warns that missing images may not appear in the CSV import result. The [CSV troubleshooting page](https://help.shopify.com/en/manual/products/import-export/common-import-issues) also describes image-download validation failure and resolution limits.

## Where TubeText fits

The [TubeText TikTok Shop Data API](https://apify.com/tubetext/tiktok-shop-product-scraper/output-schema) documents separate product-level `images` and `skus` arrays (variant options, price and stock). The published schema does not guarantee an exact image-to-variant mapping, reuse rights, media file validity, or successful Shopify import. Use authorized product research results as candidate references; confirm relationships and rights from the actual supplier or product owner before reuse. It is not an inventory synchronization or Shopify import service.

No merchant account, supplier or product has been modified. These are static examples, not a live download, import or Actor run.
