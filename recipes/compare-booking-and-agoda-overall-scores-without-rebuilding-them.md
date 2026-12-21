# Compare Booking.com and Agoda guest scores without rebuilding them

If a guest gives different scores for the room and the stay, that isn't necessarily a data error. [Booking.com's review standards](https://www.booking.com/content-moderation-policy/guest-reviews-standards.html) say the guest submits the overall score independently of the category scores. [Agoda's terms](https://www.agoda.com/info/termsofuse.html?cid=-218) describe its own review overall as an average of submitted categories, excluding missing categories. Neither rule tells you to derive a property headline from a sample of visible reviews.

## Preserve the scope of each number

1. Confirm the exact property and keep the display website separate from the review's original source. Agoda documents that it can show Booking.com reviews in a separate section. Do not recalculate these as Agoda-native reviews.
2. Record a guest's overall score and any available categories in separate fields. Record the scale and capture time. Missing categories stay missing. For Booking.com, do not replace the supplied overall with a category average even when both figures exist.
3. Use categories to investigate specific issues, not to reconstruct missing overall scores. For a property-wide comparison, label displayed headline scores and compare like time windows and populations when documented. Don't claim that your sample explains the headline.

**Fictional example:** A Booking.com review shows overall 8, cleanliness 10 and location 6. Record all three as shown. If the same review is later displayed under Booking.com on Agoda, those are two observations, not two independent guests. An Agoda-native review with an unreturned category is a different case; a blank category is not a zero.

The [TubeText Agoda reviews Actor](https://apify.com/tubetext/agoda-reviews-scraper) is an optional source for public review samples within its documented scope. This checklist does not claim that every category is available, that Booking.com is directly crawled, or that a live Actor was run.
