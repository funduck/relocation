# Time to citizenship / passport

**Key:** `time_to_apply_for_passport_citizenship`
**Section:** `## Time to citizenship / passport`
**Value shape:** `<N> years<, breakdown if the clock is composite>.` e.g. `10 years (5 as PR + 5 more).`

## Normalization

- Measure from first legal residence to eligibility to *apply* for naturalization, not to passport in hand. Processing backlogs go in `Notes`, not in the Value.
- Where the clock is composite (X years to PR, then Y more), show the breakdown.
- Assume the ordinary naturalization track for an adult non-EU national. Ignore marriage-to-a-citizen and ancestry shortcuts — they don't apply per [input/background.md](../input/background.md).
- Note whether time on a DNV counts, since for several countries it does not (see `route_availability`).

## Preferred sources

1. National citizenship/naturalization authority.
2. The country's nationality law (Wikipedia's "<Country> nationality law" is an acceptable *second* source and often the clearest summary — never the only one).
3. Immigration-law firms for current-year procedural changes.

## Search strategy

- `<country> naturalization residence requirement years 2026`
- `<country> citizenship by naturalization requirements non-EU`
- Check for recent tightening — several EU states raised residence requirements in 2024–2026.

## Pitfalls

- Years of *residence* vs years of *permanent* residence are different clocks and sources mix them.
- Some countries require continuous, uninterrupted residence; long absences reset it.
- The renunciation question belongs in `dual_citizenship_allowed`, not here — but if renunciation is required, it makes this number moot for the user, so cross-reference it in `Notes`.
