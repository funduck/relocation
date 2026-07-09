# Tax (incl. expat/DNV regime, social security)

**Key:** `effective_tax_for_individuals`
**Section:** `## Tax (incl. expat/DNV regime, social security)`
**Value shape:** `<Expat/DNV regime: name, rate, duration, cap | none>. Standard top rate <N>%. Employee social security ~<N>%.`

## Normalization

- Household composition is fixed by [input/background.md](../input/background.md). Where a country taxes jointly (France's quotient familial) or gives dependent allowances, that materially changes the effective rate — say so.
- Report three things, always: (a) any expat/DNV regime with its rate, duration, and income cap; (b) the standard top marginal rate; (c) the **employee** social-security contribution rate.
- Employee contributions only. Employer contributions are not borne by the user and must not be added in.
- Marginal ≠ effective. The top rate is a headline; where you can get an OECD effective-rate figure matching the household type in [input/background.md](../input/background.md), prefer it and label it as such.

## Preferred sources

1. The national tax authority.
2. `taxsummaries.pwc.com/<country>/individual/taxes-on-personal-income` — reliable, dated, structured.
3. OECD *Taxing Wages* (latest edition) — the only good source for effective rates on a defined household type.
4. Expat-tax blogs — for locating a regime's name only, never for its rate.

## Search strategy

- `<country> personal income tax rates 2026 site:taxsummaries.pwc.com`
- `<country> expat tax regime <name> flat rate years` (Beckham Law, impatriate regime, 30% ruling, NHR, …)
- `OECD Taxing Wages <country> <household type from input/background.md>`
- `<country> employee social security contribution rate 2026`

## Pitfalls

- **Expat regimes expire** (Spain's Beckham Law: 6 years; NL's 30%-ruling: now 5 and being trimmed). A regime that solves years 1–5 says nothing about the citizenship-clock years. Always record the duration.
- Most expat regimes require you *not* to have been tax-resident recently, and many are closed to income from a foreign employer — i.e. closed to exactly the DNV setup. Check eligibility, not just existence.
- Portugal's NHR was abolished and replaced (NHR 2.0 / IFICI) in 2024. Any source describing the old NHR is stale.
- Social security is frequently capped above a ceiling, making the *effective* rate far below the headline for a high earner. Note the ceiling.
- Do not add a "total tax burden" number. That's a derived score, and this repo does not score.
