# Compare Google Flights emissions without adding contrail risk bands

Google Flights can show a lifecycle emissions estimate in kg CO₂e and a predicted contrail warming category in the flight details. [Google's emissions documentation](https://support.google.com/travel/answer/11116147?hl=en) explains that the latter represents potential additional warming relative to the impact of fuel burn and uses historical weather. It is not a measured contrail or an add-on kilogram estimate.

1. Compare the same route, date, cabin and passenger count. Record the itinerary's exact flight numbers, legs and departure times as observed. Save the displayed lifecycle amount and its scope; distinguish it from the route-relative “lower” label.
2. Record any contrail category on its own, noting the flight or leg and whether you checked its details. Don't substitute a low value when the category is missing or unverified.
3. Label the two criteria separately. A lower displayed lifecycle estimate and a higher contrail category make a tradeoff, not a definitive net ranking. Don't use the midpoint of the category to manufacture a combined kg CO₂e total or average categories across legs.
4. Recheck the flight details if the itinerary changes. A category is an estimate, not a guarantee of conditions on the day.

**Fictional example:** A flight shows 260 kg CO₂e and high predicted contrail impact. Another shows 310 kg CO₂e and low predicted contrail impact. The first has the lower displayed lifecycle estimate; the second has the lower displayed contrail category. Do not conclude that one has lower total warming from those two fields alone.

A [Google Flights data export](https://apify.com/tubetext/google-flights-scraper) can supply itinerary candidates within its documented scope. Verify both displayed emissions values in Google Flights where needed; this checklist does not claim the Actor exports contrail categories or that any flight was booked or tested.
