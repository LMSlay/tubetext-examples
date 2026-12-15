# Verify subtitle locale after automatic translation

A subtitle marked as Brazilian Portuguese should be Brazilian Portuguese in both the delivered text and the destination's index. A matching filename alone doesn't prove that; a generic Portuguese request doesn't guarantee it. Check the language variant before allowing a repeat search to start another translation.

[Bazarr issue #3821](https://github.com/morpheus65535/bazarr/issues/3821) reports that an operator requesting `pt-BR` through the automatic path received a `.pt-PT.srt` file and the next scan still treated Brazilian Portuguese as missing. The reporter says the manual path used `.pt-BR.srt`. This is a reported workflow, not a reproduced bug or a finding about other locales or providers.

## Follow the locale through delivery

1. Record the exact media revision, target locale, chosen provider and route, source subtitle revision and request ID. Keep the requested region when the provider supports it. If a provider only accepts a generic language, treat the regional target as unverified unless independent review supports it.
2. Compare manual and automatic paths on the same approved test input. Check the provider target and returned metadata, then inspect a few region-sensitive phrases in the final subtitle with a capable reviewer. Avoid relabeling unfamiliar text merely to satisfy a missing-file scanner.
3. Match the delivered filename or track metadata to the verified variant and verify what the destination actually indexes. Confirm cue counts and timestamps are intact separately from language. Keep an existing approved track until the candidate has been checked.
4. Simulate two identical scans. After a successful, indexed match, the next scan should reuse it. If translation succeeded but indexing failed, check indexing rather than starting another billable translation. If the locale is unsupported or uncertain, report the mismatch and wait for an explicit fallback decision. Distinguish an in-flight job from a confirmed failure.
5. Check billing only against actual usage records. A second scan is not proof of a second charge, and a delivered file is not proof of just one translation. A replay test can mock submissions and count them without spending or uploading media.

## Synthetic acceptance cases

These fixtures test expected decisions, not a live Bazarr or translation run.

| Fixture | Expected decision |
| --- | --- |
| `pt-BR` is verified in content and indexed as Brazilian Portuguese | Accept |
| Request sends only generic `pt` and output locale is unknown | Hold for locale review |
| Filename says `pt-BR` but a reviewer confirms European Portuguese | Hold; do not relabel it as Brazilian Portuguese |
| Reviewed Brazilian Portuguese track has an incorrect filename | Correct packaging and re-index without translating again |
| Correct filename exists but destination still indexes it as missing | Diagnose indexing before ordering a new translation |
| An identical scan follows a verified match | Reuse the subtitle, with zero additional submissions |
| An identical scan arrives while the first request is still pending | Reconcile the existing request, do not start another |
| Manual route preserves the locale but automatic route does not | Hold the automatic path; compare the two requests |
| Provider does not support the requested region | Offer an explicit fallback decision, not a silent substitution |
| New media revision has the same title as an old one | Verify identity before reusing the old subtitle |
| Locale is right but export shifted an unrelated cue | Hold delivery and inspect timing separately |
| Request records exist but usage ledger is unavailable | Leave duplicate billing unverified |

Keep the target locale, observed content variant, indexed locale, and submission count as separate results. This makes it possible to repair packaging or indexing without doing the translation twice.
