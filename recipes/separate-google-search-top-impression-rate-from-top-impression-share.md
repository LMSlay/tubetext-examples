# Separate Search top impression rate from top impression share

A Search campaign may appear among the top ads on a high fraction of the occasions when it serves, yet reach relatively few of the top positions it was eligible for. Comparing only the first metric can make a limited-reach creative look stronger than one that serves more often.

Google's [top and absolute top metrics](https://support.google.com/google-ads/answer/7501826?hl=en) use different denominators. The rate describes the position of served ads; impression share uses an estimate of eligible opportunities. Google's Search top-rate calculations count the most prominent impression for each search, so an account's ordinary impression total is not always the appropriate denominator.

## Synthetic matched Search report

Assume each campaign report uses the same dates, devices, search scope and geography. Treat the numbers below as exact hypothetical counts for illustration: actual eligibility is estimated, and ordinary reports may not expose the underlying denominator.

| Campaign | Served-search denominator | Top appearances | Eligible top opportunities | Top impression rate | Top impression share |
|---|---:|---:|---:|---:|---:|
| A | 100 | 80 | 400 | 80% | 20% |
| B | 300 | 150 | 600 | 50% | 25% |

A has a higher top rate (80/100 versus 150/300); B has the higher top share (150/600 versus 80/400) and more top appearances. The two statements are consistent.

If there were 40 absolute-top appearances for A, its absolute-top rate would be 40/100 = 40%, not 40/80 = 50%. The latter is a derived conditional fraction among A's top appearances, not Google's absolute-top rate. Don't calculate absolute-top share from that fraction: use the corresponding official eligible-impression denominator.

Suppose A's ordinary campaign impression column instead contains 120 impressions because some searches served multiple ads from the advertiser. Dividing 80 by 120 gives 66.7%, which does not reproduce the hypothetical top rate of 80%.

## Creative comparison checklist

- Keep rate and share in separate columns. Use the official metric labels, report scope and dates; do not treat Search and Shopping placement metrics as interchangeable.
- Do not use ordinary impression counts to reconstruct a rate when multiple ads can appear for a search. An absent eligibility estimate is unknown, not zero.
- Compare CTR and conversion data at matching campaign and placement context. A change in position can affect observed response even if the creative does not change.
- Use the platform's separately reported budget- and rank-related lost-share metrics to investigate constrained reach. An observed top rate alone cannot establish why an opportunity was missed.
- A high top share does not establish profitability. Review authorized cost, conversion value and conversion definitions separately.

For creative research, [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) describes supported public video assets, including hook, offer, CTA and shots. It does not retrieve private Search auction denominators, rank, spend or conversion reports. A competitor's video is not proof that the same asset served in Search.

Reference: [Google Ads Help: impression share](https://support.google.com/google-ads/answer/2497703?hl=en), and the top-metrics documentation linked above.

Static arithmetic, not an actual report, bidding recommendation or Actor test.
