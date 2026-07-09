# Job market & net salary

**Key:** `job_market`
**Section:** `## Job market & net salary`
**Value shape:** `<Market description for the user's profession/stack>. Typical gross €<N>k/yr, net ~€<N>/mo. English-only roles: <viable | limited | rare>.`

## Normalization

- The profession, stack, and experience level are fixed by [input/background.md](../input/background.md). Research that specific profile, not "tech jobs" in general.
- Three sub-values, all required: market depth for that stack, typical **senior** compensation, and whether one can work in English without the local language.
- Report **gross annual and net monthly**, and say which. Net must be computed for the household composition in [input/background.md](../input/background.md), consistent with `effective_tax_for_individuals`.
- Cross-check the salary against the Blue Card threshold in `route_availability` — if typical senior pay sits below the threshold, the Blue Card route is theoretical for this country. That interaction is the most decision-relevant fact this criterion produces.

## Preferred sources

1. National statistics office ICT-sector earnings, or Eurostat `earn_ses` structural earnings survey.
2. Levels.fyi / Glassdoor / Golang.cafe salary guides — role-specific, self-reported. Use two of them.
3. Job boards for the English-only question: count English-language backend postings on the country's main board.

## Search strategy

- `<profession/stack from input/background.md> salary <country> 2026 senior`
- `<country> <profession> average salary Eurostat ICT`
- `<country> English speaking developer jobs` — check whether postings are genuinely English-only or "English + local language required"
- Compare the result against the Blue Card threshold recorded in `route_availability`.

## Pitfalls

- **On a DNV, this criterion is nearly irrelevant** — the user works remotely for a foreign employer and has no local labour-market access. Note that explicitly; it only bites on the Blue Card path.
- Self-reported salary aggregators skew high and are dominated by capital-city big-tech. A senior at that experience level at a local firm earns less than levels.fyi suggests.
- Gross-to-net differs by up to 20 percentage points across these countries. A higher gross is not a higher net.
- "English is widely spoken" (that's `daily_life_english_viability`) is not the same as "you can be hired without the local language". Keep them apart.
- The user's nationality (see [input/background.md](../input/background.md)) can affect hiring for defence, public-sector, and some finance employers. That belongs in `notes_for_particular_nationality`, cross-referenced from here.
