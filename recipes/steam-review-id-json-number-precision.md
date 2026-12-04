# Stop rounding Steam review IDs before you deduplicate them

If two distinct Steam records collapse into one after a JavaScript import, check the type of `recommendationid`. Valve documents it as an unsigned 64-bit identifier. JavaScript's ordinary `Number` cannot exactly represent every integer in that range. Turning an already-rounded number into a string does not give the digits back.

## Two records that become one

This is synthetic JSON, not a claim that Steam's current endpoint or an Actor sends IDs as unquoted numbers.

```js
const raw = '[{"recommendationid":9007199254740992},{"recommendationid":9007199254740993}]';
const quoted = '[{"recommendationid":"9007199254740992"},{"recommendationid":"9007199254740993"}]';
const count = rows => new Set(rows.map(r => String(r.recommendationid))).size;
console.log(count(JSON.parse(raw)));    // 1 — collision after parsing
console.log(count(JSON.parse(quoted))); // 2 — both original strings survive
```

1. Check the raw saved response or export, not just the object you already parsed. A quoted ID can remain a string throughout. If the source sends unquoted integers, use a parser that preserves their exact decimal digits, or convert from an exact-integer environment before sending data downstream. Don't run the raw fixture through ordinary JavaScript `JSON.parse` and then call `BigInt` or `String` expecting to recover the lost digits.
2. Index exact IDs as text together with the app ID. Reject a numeric ID that fails `Number.isSafeInteger` at the JavaScript boundary; reacquire the original value if possible. If you only have a rounded export, flag the rows as uncertain instead of collapsing them or guessing the missing digit.
3. Re-run a control with the two IDs above and a repeated copy of the first ID. The expected distinct count stays two. Then use the [Helpful/Recent union checklist](steam-review-dedup-helpful-recent.md) for ranking, timestamps and source provenance.

[TubeText Steam Reviews](https://apify.com/tubetext/steam-reviews-scraper) describes public review exports; check the actual fields returned in your saved dataset before assuming a stable review ID is included. The control only checks local parsing; no live records, API request or Actor run were used.

Sources: [Steamworks GetAppReviews](https://partner.steamgames.com/doc/webapi/IUserReviewsService#GetAppReviews), [RFC 8259 number interoperability](https://www.rfc-editor.org/rfc/rfc8259.html#section-6).
