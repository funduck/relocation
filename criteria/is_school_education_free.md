# School education free for residents

**Key:** `is_school_education_free`
**Section:** `## School education free for residents`
**Value shape:** `<Yes | Yes, with caveats | No>, free for residents (private/international schools extra)<; caveat>.`

## Normalization

- "Resident" means holding a legal residence permit, not citizenship. The question is whether the user's child, on a DNV or Blue Card dependent permit, gets free state schooling.
- Free = no tuition. Books, meals, transport, and mandatory contributions are not tuition; if they're material, note them.
- Ages 6–16 (compulsory schooling). Pre-school is `childcare_cost_availability`; upper-secondary and university are out of scope.

## Preferred sources

1. National ministry of education.
2. EU/Eurydice country pages on compulsory education.
3. Expat-oriented guides for the residence-permit interaction — the part ministries rarely spell out.

## Search strategy

- `<country> state school free for residence permit holders children`
- `<country> compulsory education ages tuition fees` on the ministry site
- Eurydice: `eurydice.eacea.ec.europa.eu` `<country>` funding in education

## Pitfalls

- The answer is "yes" for essentially every EU state, which makes this criterion low-information — its real content is in the caveats. Spend the effort there: enrolment deadlines, catchment rules, language-of-instruction requirements, and whether a non-native child is placed in a reception/immersion class first.
- International and private schools are *not* what this criterion asks about. Their cost belongs to `childcare_cost_availability`.
- Belgium, Luxembourg, and Ireland have significant state-funded-but-denominational or multilingual school systems; "free" is true but the practical choice is constrained. That's a `Notes` line.
- The existing country files carry only one source here ("Source 2: —"). That violates the ≥2-source rule and should be fixed on the next research pass.
