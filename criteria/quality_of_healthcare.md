# Quality of healthcare

**Key:** `quality_of_healthcare`
**Section:** `## Quality of healthcare`
**Value shape:** `<Qualitative band> — <system type>. Numbeo Health Care Index <N> (<year>).`

## Normalization

- Pair one qualitative statement (system type: universal/insurance-based; access reality) with one comparable index number, so the column is both readable and checkable.
- Access for a **residence-permit holder**, not for a citizen and not for a tourist. On a Blue Card the user is typically in the statutory system; on a DNV, private insurance is often mandatory and the statutory system may be closed to them. That distinction is the substance of this criterion.
- Capital city / national level. Regional variation (Italy's north–south split, Spain's autonomous communities) goes in `Notes`.

## Preferred sources

1. Euro Health Consumer Index or the OECD *Health at a Glance: Europe* — for outcome and access measures.
2. WHO/Europe country health profiles.
3. Numbeo Health Care Index — crowdsourced perception, acceptable as the comparable number, always dated and labelled as perception.
4. The national health-insurance body, for the permit-holder eligibility question.

## Search strategy

- `OECD health at a glance Europe <country>`
- `<country> health insurance residence permit holder eligibility statutory`
- `<country> digital nomad visa private health insurance requirement`
- Numbeo `health-care/rankings_by_country.jsp` for the index, one pull for all countries.

## Pitfalls

- Numbeo's health index is a satisfaction survey, not an outcomes measure. Do not present it as quality. Do not rank on it.
- "Universal healthcare" says nothing about waiting times, which is the thing that actually differs (Ireland and Portugal have long waits; both are "universal").
- DNV holders are frequently excluded from the statutory system for the first year or entirely — a large practical difference that the "universal" label hides.
- Existing files carry vague values ("Very good", "Weaker relative to the other 11"). The comparative phrasing edges toward ranking and should be replaced with the index number plus a factual system description on the next pass.
