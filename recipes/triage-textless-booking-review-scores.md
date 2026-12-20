# Triage hotel ratings that have no written feedback

A 3/10 with no comments is a valid rating, but it is not evidence of a cleaning, noise, or check-in problem. Keep it in the score trend. Leave it out of issue counts unless the guest supplied relevant evidence.

## A small report with three separate lines

1. **Platform snapshot:** record the property, platform, headline score, displayed count, and when you observed the page. Booking.com says more recent reviews can carry more weight and that guests enter the overall score and category scores separately. The snapshot is not an average you can reproduce from a visible slice.
2. **Visible score sample:** choose one source, time window, and sorting/filter policy. Count all visible rows with a score, including rows with no text. Label the result with its actual dates and sample size; a capped export is not the entire review population.
3. **Evidence of recurring problems:** count issues only in guest-supplied comments, and record how many rows actually included comments. A platform-generated label such as “Poor” is not a comment. If text is missing from an export and you have not checked the source page, mark it “not observed,” not “guest left no text.”

| Example guest score | Guest-supplied comment | Score sample | Issue evidence |
| --- | --- | --- | --- |
| 3/10 | None observed | Include | Cause unknown |
| 6/10 | Street noise woke us up | Include | Noise |
| 8/10 | Traffic was loud before dawn | Include | Noise |
| 10/10 | The room was spotless | Include | No negative issue stated |

These four fictional rows average 6.75/10. Two of the three rows with text mention noise. Neither figure is the hotel's Booking.com score, a complaint rate for all guests, or an explanation of the 3/10.

## Where TubeText fits

The [TubeText Agoda & Booking.com Reviews API](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) exposes review source, guest rating, review date, and text fields in its published schema. Its Booking.com rows are the subset displayed on Agoda. Keep them labeled as such, and record the direct Booking.com headline separately when you need it. This is a static example, not a live export or a test of coverage.

Sources: [Booking.com guest-review guidelines](https://www.booking.com/reviews_guidelines.en-gb.html) · [Apify input and source scope](https://apify.com/tubetext/agoda-reviews-scraper/input-schema)
