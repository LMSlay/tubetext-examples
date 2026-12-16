# Verify the requested Portuguese subtitle variant reaches the viewer

A menu may offer Portuguese (Portugal) and Portuguese (Brazil) separately, but the selection is lost if the handoff reduces both to `pt`. Fix the selection or label before paying to regenerate subtitles.

1. Record the exact requested locale, the provider's original track label and stable track ID, and the label and ID actually delivered to the player. Keep the provider label alongside any standardized tag. Case normalization is fine; dropping the region is not. Map custom provider codes only when the provider's mapping is documented or otherwise verified.
2. For a strict regional preference, match only an explicit verified region. Bare `pt`, unlabeled tracks and unverified aliases go into a separate review list. A known other region is not a match. If you offer a fallback, label it and let the viewer opt in rather than silently substituting it.
3. Select and play the actual delivered track. Check that the player label and stable ID match the approved assignment, and have a Portuguese speaker review representative text if the source label or content is uncertain. A matching metadata tag is not proof of the words on screen. If you cannot verify the variant, mark it unknown rather than guessing from one word.

| Strict request | Provider track | Player track | Decision |
| --- | --- | --- | --- |
| `pt-PT` | `pt-PT` | Same track, tagged `pt-PT` | Verify playback. |
| `pt-PT` | `pt-BR` | Not selected | Correct exclusion. |
| `pt-PT` | `pt` | Labeled `pt-PT` | Unverified region; do not count as a match. |
| `pt-BR` | `pt-BR` | Same track, labeled `pt` | Restore the verified label and retest selection. |
| `pt-PT` | Unverified vendor alias | Any | Keep raw value and review before mapping. |

[Stremio-SubSense #31](https://github.com/NepiRaw/Stremio-SubSense/issues/31) reports Brazilian Portuguese tracks being returned for a European Portuguese preference. The report motivates these static checks; this guide does not confirm what caused the issue or claim a fix. Do not overwrite approved captions if only the track selection or label is wrong.
