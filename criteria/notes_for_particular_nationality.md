# Notes for the user's nationality

**Key:** `notes_for_particular_nationality`
**Section:** `## Notes for [nationality] nationals` (nationality from [input/background.md](../input/background.md))
**Value shape:** Prose. Permit-access reality → dual-citizenship consequence → banking/sanctions friction.

## Normalization

- The nationality comes from [input/background.md](../input/background.md). If that file changes, this criterion's section heading and every country's content change with it.
- Cover three things, in order:
  1. **Permit access.** Is the route in `route_availability` actually open to nationals of that country in practice — consulate operating, visa appointments obtainable, processing times, proof-of-funds provenance requirements?
  2. **Dual citizenship.** Restate the `dual_citizenship_allowed` consequence for that nationality specifically, since it is the fact most often gotten wrong.
  3. **Banking / sanctions.** Account opening, SEPA access, card issuance, and the provenance-of-funds burden.
- **This criterion is context, not a comparable value.** It is deliberately kept out of the summary table in `output/RESULTS.md` and rendered as a per-country subsection instead.
- State the legal/administrative position. Do not advise on sanctions circumvention, and do not speculate about individual outcomes.

## Preferred sources

1. The destination country's consular service pages for citizens of that nationality, and its foreign ministry's current entry rules.
2. EU Council sanctions pages and the country's own implementing measures, for the banking picture (where the nationality is subject to EU sanctions regimes).
3. The country's immigration authority, where it names target nationalities.
4. Reputable press for processing-reality reporting — always labelled, never as the sole source for a legal claim.

## Search strategy

- `<country> visa appointments <nationality> citizens 2026`
- `<country> bank account opening <nationality> citizens residence permit`
- `EU sanctions <nationality> nationals bank deposits EUR limit` (where applicable)
- `<country> residence permit <nationality> nationals restrictions`

## Pitfalls

- Where sanctions apply: the EU's €100k deposit cap and account-opening restrictions typically target citizens *without EU residence*. A residence permit generally lifts them — the timing of that lift is the useful fact, and the archive gets it wrong.
- "Open on paper" and "appointment obtainable within a year" are different. Record both.
- Some countries suspend tourist visas for a nationality but not work/residence permits. Do not read across from one to the other.
- Renouncing the prior citizenship is a slow, refusable process. Where a country requires renunciation (`dual_citizenship_allowed`), that is a hard practical blocker, and it belongs here as well as there.
- Post-2022 conditions change fast. The freshness rule matters more for this criterion than any other — prefer sources from the current year.
