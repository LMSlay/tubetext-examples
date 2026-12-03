# A matching model number does not make a replacement part the same product

I maintain TubeText. This checklist uses fictional offers, not a live shop test or Actor run.

A [public price comparison incident](https://github.com/tekeogluorhan-ctrl/Sat-Paneli/issues/20#issuecomment-7353085670) grouped a replacement coffee pot with a complete appliance. The model string appeared in both. That string can identify **what the part fits**, not what the merchant will ship. [Google’s MPN instructions](https://support.google.com/merchants/answer/6324482?hl=en) make the same distinction for feed data: use the item’s assigned manufacturer part number, not the original manufacturer’s data merely to advertise compatibility.

| Synthetic listing | Classify before comparing |
| --- | --- |
| “AC-42 coffee machine,” €95 plus €5 delivery | Whole appliance; visible total €100 |
| “Replacement pot for AC-42,” €19 plus €4 delivery | Accessory, not an alternative €23 machine |
| “AC-42 coffee machine,” €89; delivery not quoted | Comparable item, delivered total unknown |

Open the merchant page and confirm the exact sellable item in the title, what’s included and the merchant’s own item identifiers if present. Treat “for,” “compatible with,” “spare,” and local-language equivalents as clues, not automatic exclusion rules. A set that includes the machine and a spare pot is not the same as just the pot, and it may not have the same price basis as the machine alone.

Only sort by delivered price once product identity, condition, destination and fees match. If a cost is unknown, don't sort it as zero. [TubeText's idealo output](https://apify.com/tubetext/idealo-price-scraper/output-schema) documents public offer snapshots for its supported markets; a matching search result is not a confirmed checkout item. This guide does not establish coverage of the site in the public incident. For offers already verified as the same item, use [the shipping comparison checklist](idealo-compare-price-including-shipping.md).
