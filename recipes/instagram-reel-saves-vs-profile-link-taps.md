# Can you attribute Instagram profile link taps to a Reel?

A Reel’s saves and shares describe interaction with that media. **Profile link taps are an account metric.** If two Reels ran in the same week, that total does not say which Reel brought visitors to the profile.

[Meta’s Insights reference](https://developers.facebook.com/docs/insights/references/) separates media insights from professional-account insights. The [account reference](https://developers.facebook.com/docs/graph-api/reference/shadow-ig-user/insights/) lists `profile_links_taps`. Check which per-media metrics the account and reporting surface actually expose; public Reel URLs alone do not grant access to a creator’s private insights.

**Synthetic week:** Reel A shows 20 saves and 6 shares; Reel B shows 8 saves and 19 shares. The account reports 9 profile link taps. You can say A had more saves and B more shares. You cannot report 9 taps for either Reel or divide the same 9 by each Reel’s reach. Even if all explicit calls to action point to the profile, visitors can arrive from older posts, search or elsewhere.

Keep a separate row for each scope:

| Scope | Record | Do not infer |
| --- | --- | --- |
| Reel | ID, report dates, reach, saves and shares when available | Link clicks or unique visitors from the sum of interactions |
| Profile | Account, same observation window, link taps | A specific originating Reel |
| Destination | Tagged arrivals when available and settled orders separately | Identical click and arrival totals, or revenue without a matched order |

If the same tagged bio URL is used for every Reel, its visits can be labeled as bio traffic, not per-Reel traffic. Keep origin unknown when the link or path does not distinguish posts. Timestamped transcript or on-screen notes can explain which calls to action the Reels contained; they do not attribute clicks. No account report or paid Actor was used for this example.
