# Check captions on a Shopify product video, not just its alt text

A Shopify product video can have an accessible name and still be missing the words a shopper needs to follow a demo with the sound off. Shopify’s [Liquid video example](https://shopify.dev/docs/api/liquid/objects/video) shows an `aria-label` on the player; Shopify’s [theme guidance](https://shopify.dev/docs/storefronts/themes/best-practices/accessibility#video) calls for closed captions separately.

## Check the storefront in three places

Open the exact product video in the storefront or theme preview. Listen once, then mute it and turn on captions in the player if there is a control. Check one instruction at the beginning, another in the middle, and the closing instruction. If the page lazy-loads media, start playback before inspecting the player.

| Fictional demo | What the shopper should be able to read |
| --- | --- |
| 00:03: “Twist until it clicks.” | The instruction appears while it is spoken. |
| 00:12: The latch clicks off-camera. | A caption identifies the audible click if it carries the confirmation. |
| 00:23: “Wait until the green light stops blinking.” | The final instruction is present and in sync. |

For a native HTML video, a `track` with `kind="captions"` is one [documented way to supply captions](https://www.w3.org/WAI/WCAG22/Techniques/html/H95). Still check that it loads and displays. For YouTube or Vimeo media, Shopify [renders an iframe](https://shopify.dev/docs/storefronts/themes/product-merchandising/media/support-media), so check the embedded player’s caption menu. Absence of a visible `track` in the outer page does not rule out captions in the embed or text burned into the video.

If the product page only has alt text or a paragraph below the clip, keep those and add synchronized captions through the player or theme you actually use. Review any generated caption file against the final uploaded edit, and verify it again in the storefront. This is a synthetic checklist, not a test of a live shop.
