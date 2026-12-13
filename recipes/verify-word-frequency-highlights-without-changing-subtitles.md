# Verify word-frequency highlights without changing the subtitles

Highlighting uncommon words can help a learner notice unfamiliar vocabulary. It should not rewrite what the speaker said, shift a cue, or mark a missing dictionary entry as rare. In [Mizune issue #126](https://github.com/finchett/Mizune/issues/126), a user asked for adjustable highlighting that leaves ordinary words alone. This checklist describes how to verify such an overlay; it doesn't claim the issue's feature has shipped.

## Keep the subtitle and hints separate

Store each hint against the exact subtitle revision, cue and text span. Render it as a layer the viewer can turn off. The original visible words, punctuation, line breaks and cue timing should still be present. Unless a different export is explicitly requested, export the source cue text and timing without the hint layer. If your app produces an annotated export, label it as such; don't replace the unannotated deliverable.

Record the language and frequency source, including its version and the scale the threshold uses. Word ranks are not comparable across arbitrary languages or corpora. A common surface form can have multiple meanings, and an inflected word may not map cleanly to one dictionary entry. When a lookup is missing or ambiguous, leave it unclassified or say “frequency unknown.” A learner's known-word list is a separate personal preference, not proof of population frequency.

## Run a small fixture through the actual viewer

Use a fictional cue with a common word, a known low-frequency entry, a repeated word, a proper noun with no entry, and an ambiguous form. Set their ranks in a mock dictionary so a test doesn't depend on current web lookups.

| Test | Pass condition |
| --- | --- |
| Overlay off | Original cue content, timing and ordering remain unchanged. |
| Threshold changes | Only eligible matches change appearance; repeated words are anchored to the intended occurrences. |
| Unknown or ambiguous entry | The word remains unclassified rather than being promoted to rare. |
| Track or subtitle revision changes | Old highlights aren't applied to another language, episode, edit, or different span. |
| Selected word is highlighted | An additional visual cue such as a subtle underline makes the distinction independent of color; text remains readable. |
| Copy and export | A plain subtitle export retains unannotated cue content and timings. Open it independently and verify the intended file, not only a preview. |

The [W3C guidance on use of color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) explains why color alone should not mark a distinction. Check how your chosen indicator works at typical playback size and with the overlay off. If learning state is private, test using synthetic state locally rather than sharing a real vocabulary deck or viewing history.

A successful export is not enough if the original transcript changed; a visually pleasing overlay is not enough if it was attached to a stale cue. Accept the feature only when both the hint and the unchanged subtitle can be verified independently. This guide uses fictional data and does not benchmark a frequency dictionary or a live player.
