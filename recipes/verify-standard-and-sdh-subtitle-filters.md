# Verify standard and SDH subtitle filters

A successful provider connection only shows that the service answered. It doesn't show that the search returned the requested language, release, and subtitle type.

Use a controlled catalog or fixtures from a source you're allowed to test. Keep the media ID, episode, release, and locale fixed (for example, Brazilian Portuguese, not generic Portuguese). Use one known standard subtitle and one known SDH subtitle for the same fixture. SDH means subtitles for deaf and hard-of-hearing viewers; use known labels rather than guessing from one sound-effect cue.

| UI mode | Expected fixture results |
| --- | --- |
| Standard only | Standard only |
| SDH only | SDH only |
| Either | Both available kinds |
| Either, standard-only fixture | Standard |
| Either, SDH-only fixture | SDH |
| Different release or locale | Neither of the original two fixtures |

Check the provider-side result and the displayed list separately if both are observable. If the provider returns both but the UI displays only one, check application filtering. If the provider returns only one, check the meaning of the option sent to the provider, pagination, release matching, and locale before treating the other kind as unavailable. If a label is unclassified, keep it unknown rather than silently treating it as standard or SDH. Avoid logging keys or private captions.

Only regenerate a subtitle if the approved version really cannot be found and regeneration is authorized. This static checklist was motivated by [HolyArrs #2445](https://github.com/HolyArrs/HolyArrs/issues/2445); the report does not establish a general cause or a released fix, and no service call was made here.
