# Separate trial and post-share views in a Reel report

[Meta's Trial Reels guide](https://about.fb.com/news/2024/12/trial-reels-try-content-non-followers-first-see-what-perfoms-best/) says a trial is initially shown to nonfollowers. It may reach some followers indirectly before general sharing, and the optional auto-share setting does not prove that a particular Reel was shared. Record when sharing actually happened, not when a timer was expected to end.

1. Keep the exact Reel ID, trial start, verified general-share time, and timestamped owner metric readings. A public profile export can show what was visible at capture; it does not establish the trial start or owner report values.
2. Subtract two readings only when they are for the same Reel, metric definition, scope, and source. If the first comparable reading is after sharing, report growth **since that reading**, not all post-share growth. Never use absence as zero.
3. Keep a count of missing readings and include trials that were never shared. Comparing selected winning trials with ordinary Reels does not measure the causal effect of starting with a trial.

**Fictional example:** A Reel is shared at noon. Comparable owner views show 1,050 at 12:30 and 1,380 at 18:00, with no reading at noon. Report 330 additional views from 12:30 to 18:00. Total post-share growth is unknown; 1,380 is not the post-share gain and 330 is not a follower count.

The [TubeText Reels product](https://apify.com/tubetext/instagram-reels-transcript) documents public Reel inputs and play data. Use this as public inventory, not as a substitute for the creator's Trial Insights or proof of share timing. This is a static reporting example, not a live run.
