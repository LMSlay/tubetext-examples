# Verify the exact product in each ad shot

A model can describe a product correctly and still produce a shot of the wrong variant. In [an Adforge operator report](https://github.com/Julian-Win-Stack/adforge/issues/1806), the maintainer reported incorrect headphone depictions across three ads for the first merchant. The report motivates checking the delivered frames, not just the brief or model notes.

## Review source and final export side by side

1. **Pin the item.** Record the approved SKU, variant and identifying features visible in the shot: a button layout, trim color, port position, packaging text, or connector type. Keep a reviewed reference image or source frame. A similar product name is not evidence of the same SKU.
2. **Make a short shot log.** For every identifiable product shot, record final time range, source asset and time range, and whether the shot copies, crops, composites, or redraws the product. Compare the final frame to the approved reference, especially when a crop hides the distinguishing feature or a generated cut changes it.
3. **Keep usage rights separate.** A match answers what the product is, not whether you may use the source in an ad. Track permission or ownership for the exact asset and intended use. A publicly visible listing or a model's description does not establish permission.
4. **Hold just the affected shots.** Mark mismatches and unresolved identity or permission for replacement. After edits, recheck the encoded deliverable before release; do not approve a render based on a source clip that never appears in it.

| Synthetic case | Decision |
| --- | --- |
| Approved variant has one side button; rendered shot shows two | Hold for identity mismatch. |
| Crop hides the only distinguishing feature; no other verified evidence | Hold as unverified, not a confirmed mismatch. |
| The frame matches but usage permission is unknown | Hold for rights separately. |
| Exact source, visible features, and usage permission confirmed | Pass this shot check; review the rest of the ad separately. |

[TubeText Video Breakdown](https://apify.com/tubetext/video-breakdown-ai) samples frames and can help locate candidate moments in supported, authorized footage. It is not a pixel-level review of the final render, a SKU verifier, or proof of rights. No ads, images, or product footage were created or inspected to test the synthetic examples.
