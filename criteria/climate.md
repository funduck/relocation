# Climate / heat

**Key:** `climate`
**Section:** `## Climate / heat`
**Value shape:** `July average high <N>°C (<city>).` Plus a `Notes` line on recent heatwave extremes.

## Normalization

- **July mean daily maximum temperature, °C, capital city**, from a recent climate normal (1991–2020 WMO normals, or the most recent decade).
- The criterion's stated intent is *avoiding heatwaves* ([input/criteria.md](../input/criteria.md)). The July mean high alone hides that, so always add a `Notes` line with observed recent extremes (2024/2025 European heatwaves reached 40–46°C across southern Europe).
- One city per country, the capital, for comparability. Coastal-vs-inland matters enormously in Spain, Italy, and Greece — note the alternative city rather than swapping the Value.

## Preferred sources

1. National meteorological service climate normals.
2. Copernicus Climate Change Service — European State of the Climate, and the annual summer reviews. Best source for the heatwave/extremes half.
3. Current Results or Weather Atlas — convenient cross-country July-high tables, acceptable as the second source.

## Search strategy

- `Copernicus European summer <year> review heatwave`
- `<capital> average July high temperature climate normal 1991-2020`
- `Current Results average July high temperatures Europe` — one table for all countries.

## Pitfalls

- Mean daily *maximum* ≠ mean daily temperature ≠ record maximum. The Value is the mean daily max. Sources label all three as "average July temperature".
- The trend is the point, not the normal: a 1991–2020 normal already understates 2024–2026 summers. Say so.
- Humidity and tropical nights (min > 20°C) drive heat stress more than the daytime high. If a source gives tropical-night counts, that's a valuable `Notes` line.
- Do not rate climate as good or bad. Record temperature; the user judges.
