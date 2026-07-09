# Daily-life English viability

**Key:** `daily_life_english_viability`
**Section:** `## Daily-life English viability`
**Value shape:** `<Description of everyday-English viability>. EF EPI <year>: <score>, <band>.`

## Normalization

- **A reported factor, not a filter** — [input/criteria.md](../input/criteria.md) says so explicitly. Never let a low value exclude a country, and never phrase it as a disqualifier.
- "Daily life" means: doctor's appointments, schools, landlords, banks, and municipal offices — *not* the workplace (that's `job_market`) and *not* naturalization (that's `language_requirement_for_citizenship`).
- Pair a qualitative statement with the EF English Proficiency Index score and band, so the column has one comparable number.
- Bureaucracy is the real test: many countries where "everyone speaks English" nonetheless conduct all official business in the national language. Say which.

## Preferred sources

1. EF English Proficiency Index — annual, scored, ranked, covers all in-scope countries.
2. Eurobarometer surveys on language knowledge — the "can hold a conversation in English" share.
3. Expat surveys (InterNations Expat Insider, "Ease of Settling In") — as colour, labelled as perception.

## Search strategy

- `EF English Proficiency Index <year> Europe` — one table, all countries.
- `Eurobarometer Europeans and their languages English speakers percentage`
- `<country> government offices English language services expats`

## Pitfalls

- Existing country files fill this from job-market sources and say so ("Qualitative signal … not independently sourced as its own data point"). That fails the ≥2-source rule and should be fixed with EF EPI + Eurobarometer.
- The Netherlands, Ireland, and Malta sit at one extreme; France, Italy, Spain, and Belgium's Wallonia at the other. Don't let the national average hide a regional split — Belgium especially.
- EF EPI's sample is self-selected test-takers, which biases it upward for countries with small, motivated test populations. Label it as an index, not a measurement.
- Ireland and Malta are anglophone. The Value should say so plainly rather than quoting an EPI score that doesn't apply.
