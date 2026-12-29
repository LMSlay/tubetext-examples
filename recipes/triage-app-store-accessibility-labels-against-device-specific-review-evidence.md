# Triage App Store accessibility label issues by device and task

An App Store accessibility label and a customer review are different kinds of evidence. A label is a declaration of supported features for a device family; a review can describe a particular task that still causes trouble. Neither establishes that every screen was tested on the current build.

Apple's guidance explains that supported features should allow people to finish the app's common tasks, including core functionality, first use, sign-in, purchases where offered, and settings. Labels are presented for the relevant device family on supported OS versions. If a developer has not supplied information, the product page may indicate that support has not been declared; this is different from an affirmative declaration of no features.

## Turn the review into a test rather than a compliance score

Fictional example: a reading app has declared VoiceOver support for iPhone. Its iPad declaration is not supplied.

| Evidence | What to do |
| --- | --- |
| iPhone review: purchase button has no spoken label | Test that purchase flow on the indicated device and build |
| iPad review: login is difficult with VoiceOver | Test iPad login separately; do not infer the iPhone flow failed |
| Review says only “not accessible” | Preserve the issue and mark missing device, feature, or task |
| Tester reproduces the purchase blocker on a specified iPhone build | Record the verified failure, steps and version |
| Tester completes one purchase flow | Record a pass for that exact test, not for the whole app |

For each report, record the store app ID, storefront, review date, available app version, task, assistive feature, stated device family, and details that remain unknown. Preserve the public label and observation time independently. Retest the specific task with the relevant system setting and device; do not use the review date to guess a build or device. One review can suggest several tests, but does not prove several underlying defects.

The developer can use the full Apple evaluation criteria to review the declaration after testing, preferably including feedback from people who rely on the feature. Do not change the declaration based on a keyword count or claim legal compliance from the sample.

[TubeText App Reviews API](https://apify.com/tubetext/google-play-reviews-ai) provides public review text, rating, date and app version where available. The app review feed does not reliably establish device family or collect and verify the accessibility declarations, and we do not claim that it tests the app. Obtain the label separately and use the reviews only to prioritize reproducible QA. The examples are fictional; twelve static classification checks passed, not a live app accessibility audit or Actor run.

Sources: [Apple overview of Accessibility Nutrition Labels](https://developer.apple.com/help/app-store-connect/manage-app-accessibility/overview-of-accessibility-nutrition-labels/) and [Apple developer training on evaluation](https://developer.apple.com/videos/play/wwdc2025/224/).
