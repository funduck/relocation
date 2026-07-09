# Cost of living — rent

**Key:** `cost_of_living_rent`
**Section:** `## Cost of living — rent`
**Value shape:** `€<N>/mo, 1BR city centre<, city name if not the capital>.`

## Normalization

- **1-bedroom apartment, city centre, capital city**, monthly, in EUR. This is the convention every existing country file already uses — do not change it without changing all of them.
- The household (see [input/background.md](../input/background.md)) is larger than a single person, so a 1BR is not what they'd actually rent. The 1BR figure is the *comparable index*, not a budget. If you also record a larger-unit figure, put it in `Notes`.
- Use one snapshot date across all countries in a refresh pass. Mixing Numbeo's March and September pulls makes the column incomparable.
- Where the likely destination city is not the capital (Barcelona, Milan), record the capital for comparability and the alternative in `Notes`.

## Preferred sources

1. Numbeo — cost-of-living, rent, `itemId=26` (1BR city centre), Europe region. Record the "data to <date>" stamp it prints.
2. Eurostat HICP / house-price and rent indices — for direction of travel, not absolute levels.
3. Expatistan or Wise — as the required second, cross-checking source.

## Search strategy

- Numbeo's `region_prices_by_city?itemId=26&region=150` table gives all countries in one pull. Do that once per refresh rather than 17 separate lookups.
- `<capital> average rent 1 bedroom city centre 2026` to sanity-check the Numbeo figure against local listings.

## Pitfalls

- Numbeo is crowdsourced and thin for small capitals (Valletta, Luxembourg City, Sofia). Low sample size ⇒ note it rather than presenting a false precision.
- Rent controls and tourist-let pressure make the *advertised* rent diverge sharply from the *achievable* rent (Lisbon, Dublin, Amsterdam). Worth a `Notes` line.
- Do not roll utilities, deposits, or agency fees into the number. Rent only.
- Numbeo alone does not satisfy the ≥2-source rule.
