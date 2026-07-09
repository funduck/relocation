# Air pollution (PM2.5)

**Key:** `air_quality`
**Section:** `## Air pollution (PM2.5)`
**Value shape:** `PM2.5 <N> µg/m³ (<capital>, <year> annual mean). <Above | Below> WHO guideline of 5 µg/m³.`

## Normalization

- **Annual mean PM2.5 in µg/m³**, capital city, most recent full year. A number, not a band — the existing files' "Moderate" / "Higher (worse)" values are not comparable and should be replaced.
- Always state the reference: WHO 2021 guideline is 5 µg/m³ annual mean; the EU's revised Ambient Air Quality Directive limit is 10 µg/m³ from 2030. Both are context, not a score.
- Capital city for comparability; note if the likely destination city differs materially.

## Preferred sources

1. European Environment Agency — country air-quality profiles and the European Air Quality Index. Authoritative, station-based.
2. IQAir World Air Quality Report — annual, city-level, easy cross-country pull. Good second source.
3. WHO Ambient Air Quality Database.

## Search strategy

- EEA `Europe's air quality status <year>` report — one pull covers all countries.
- IQAir `world-air-quality-report` — city table.
- `<capital> PM2.5 annual mean <year> µg/m3`

## Pitfalls

- PM2.5 and PM10 are different pollutants; sources abbreviate both as "particulate matter". This criterion is PM2.5.
- Station siting drives the number: a roadside station reads far higher than an urban-background one. EEA labels station type; prefer urban background, and say which you used.
- Bulgaria, Poland, and northern Italy have solid-fuel domestic heating that makes *winter* means far worse than the annual mean suggests. If a seasonal figure exists, note it.
- Do not convert to AQI. AQI is a piecewise, country-specific scale and is not comparable across the reports above.
