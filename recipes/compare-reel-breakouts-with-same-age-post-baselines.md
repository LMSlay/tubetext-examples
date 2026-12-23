# Compare a Reel breakout against same-age post baselines

After a breakout, a subsequent Reel can have fewer plays than the peak while still performing better than the creator's earlier posts. A single drop is not evidence of a distribution penalty or of a newly failed content format.

This is an example of a descriptive content-research workflow, not an algorithm diagnosis or a prediction.

## Collect comparable snapshots

1. Choose a fixed observation age (for example, seven days after publication, with a small documented collection-time tolerance). Record the actual retrieval time, posting time, shortcode, platform, metric definition, and account. Do not substitute today's cumulative counts for historical same-age counts.
2. Sort by actual publication time, not profile display order. Keep the same eligibility criteria for the preceding and following posts. Deduplicate observed shortcode within the account. Resolve missing posts or label the window incomplete; a missing count is not zero.
3. Exclude or separately label different distribution scopes, paid boosts, or changes in reporting definitions where known. Use authorized first-party analytics for those flags. Do not combine distinct platforms or counts of existing followers with plays.
4. Freeze the baseline rule and the two following windows before collecting the data. This example uses five successive posts before and five in each subsequent window solely to keep the example short. Choose a larger window if useful; do not remove weak posts to make a result look better.

[TubeText Instagram Reels Transcript](https://apify.com/tubetext/instagram-reels-transcript) provides profile-input play counts (when available), posting time, shortcode, opening lines, transcripts and optional visual text. It can help preserve what the compared posts actually said. See the [output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema). The public output does not show an historical same-age count series, audience reach, retention or follower attribution. The optional cached snapshot's `cachedAt` is its creation timestamp, not a new observation; label it as such. Collect prospective comparable snapshots only from authorized data and retain their actual acquisition times. Do not treat a capped or partially returned profile list as a complete sequence.

## Interpret against the baseline, not the outlier

Toy data (invented, not retrieved from a creator):

- Previous five comparable posts have median 1,000 plays.
- Breakout: 10,000 plays.
- Next post: 1,800 plays, or 82% below the breakout, yet 80% above the prior median.
- Following window 1 median: 2,200. Window 2 median: 2,200.

A predeclared descriptive rule of both subsequent medians being at least twice the prior median would mark this example as sustained. It would *not* establish that the breakout caused the later performance. Different subjects, posting cadence, account growth, other distribution or changes in the counting method can all matter. If comparing many breakout events with overlapping windows on the same accounts, do not treat the events as independent trials.

## Static example

The code assumes the input sequence and age/measurement scope have already been checked. A flag of false means not comparable. It makes no network requests and does not execute an Actor.

```js
const med = xs => {
  if (xs.length !== 5 || !xs.every(x=>Number.isFinite(x)&&x>=0)) return null;
  return [...xs].sort((a,b)=>a-b)[2];
};
const compare = ({before, spike, after1, after2, comparable}) => {
  if (!comparable || !Number.isFinite(spike) || spike < 0) return null;
  const base=med(before), m1=med(after1), m2=med(after2);
  if (base===null || base===0 || m1===null || m2===null) return null;
  return {relative:spike/base,nextVsBaseline:after1[0]/base,
    nextVsPeak:spike===0?null:after1[0]/spike,
    sustained:m1>=2*base && m2>=2*base};
};
const sample={before:[900,1100,1000,1200,800],spike:10000,
  after1:[1800,2200,2300,2500,2000],after2:[2000,2100,2200,2300,2400],comparable:true};
const result=compare(sample);
const assert=(ok)=>{if(!ok)throw Error('check failed')};
assert(result.relative===10);
assert(result.nextVsBaseline===1.8);
assert(result.nextVsPeak===0.18);
assert(result.sustained===true);
assert(compare({...sample,after2:[900,1000,1100,1200,1300]}).sustained===false);
assert(compare({...sample,before:[0,0,0,0,0]})===null);
assert(compare({...sample,after1:[1800,2200,2300,2500]})===null);
assert(compare({...sample,after1:[1800,2200,null,2500,2000]})===null);
assert(compare({...sample,comparable:false})===null);
console.log(result);
```

For content review, map the eligible rows back to their original openings and transcript timestamps. Record observations (e.g. recipe demonstration or customer example) as human-coded labels with evidence, then compare similarly aged posts within that scope. This does not measure genuine audience attention or conversion.

Use a creator's own Insights for authorized audience metrics; [Meta's Reels Insights help](https://srt.facebook.com/help/instagram/202865988324236/) distinguishes plays/views, audience and watch-time measures. If the source or measurement scope changes, report it instead of merging the counts. Read the [Actor input](https://apify.com/tubetext/instagram-reels-transcript/input-schema) and [current pricing](https://apify.com/tubetext/instagram-reels-transcript/pricing) before optional processing; starts and result events may be billed. This is a static methodology demonstration, not evidence of account growth, actual charges or results delivered.
