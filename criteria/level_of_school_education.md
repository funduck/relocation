# School education level

**Key:** `level_of_school_education`
**Section:** `## School education level`
**Value shape:** `OECD PISA <year> average <N>.`

## Normalization

- The mean of the three PISA domains (reading, mathematics, science) for the country, from the most recent cycle. Existing files use PISA 2022; PISA 2025 results are due — if published, migrate **all** countries in the same pass or none.
- One number, one cycle, all countries. Never mix cycles across country files.
- OECD average for the cycle goes in `Notes` as the reference point. It is context, not a ranking.

## Preferred sources

1. OECD — *PISA <year> Results, Volume I* (the official report).
2. OECD Data Explorer, for the per-country per-domain figures.
3. World Population Review's PISA table — convenient, and acceptable as the second source.

## Search strategy

- `OECD PISA 2025 results volume I country means` (check whether the cycle has landed)
- `PISA <year> <country> reading mathematics science mean score`

## Pitfalls

- PISA measures 15-year-olds' outcomes, heavily confounded by demographics. It is a proxy for "level of school education", not a measurement of it. Say that once in `Notes`; do not editorialize per country.
- Cyprus, Malta, and Luxembourg have small cohorts and volatile scores between cycles.
- Do not rank countries by score, and do not write "best"/"worst". Record the number.
- Some sources quote only the maths score as "the PISA score". Confirm you have the three-domain mean.
