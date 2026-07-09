# Route availability

**Key:** `route_availability`
**Section:** `## Route availability`
**Value shape:** `DNV: <yes, €N/mo threshold | no>. Blue Card: <yes, €N/yr threshold | no — opted out>. Route time counts toward PR: <yes | no | DNV no, Blue Card yes>.`

## Normalization

- Only the two routes in [input/routes.md](../input/routes.md) are in scope: Digital Nomad Visa and EU Blue Card. Do not research golden visas, student routes, or family reunification as entry routes.
- Income/salary thresholds are for the whole household (family of 2+1 per [input/background.md](../input/background.md)), not a single applicant. If a source gives a single-applicant figure, note the family uplift separately rather than silently substituting it.
- Thresholds in the country's own currency get converted to EUR, with the rate's date recorded.
- For every country, also answer the Bulgaria-first question from `input/routes.md`: after how many months can a Bulgarian Blue Card holder move here under intra-EU mobility, and does Bulgarian time count toward this country's EU Long-Term Residence clock?

## Preferred sources

1. The country's own immigration authority (e.g. `migration.gv.at`, `ind.nl`, `inis.gov.ie`).
2. EU Commission Home Affairs / EU Immigration Portal Blue Card pages — `home-affairs.ec.europa.eu/.../eu-blue-card-<country>_en`. Authoritative on mobility mechanics.
3. `apply.eu/BlueCard/<Country>/` — good for threshold figures, cross-check against #1.
4. Immigration-law firms and relocation blogs — last resort, and never as the sole source for a threshold.

## Search strategy

- `<country> EU Blue Card salary threshold 2026 site:home-affairs.ec.europa.eu`
- `<country> digital nomad visa income requirement 2026`
- `<country> Blue Card intra-EU mobility 12 months long-term residence`
- Check whether the country opted out of the Blue Card Directive at all (Denmark and Ireland historically did — Ireland is in scope, so this matters).

## Pitfalls

- **DNV time usually does NOT count toward PR or citizenship; Blue Card time usually does, often accelerated.** These are different clocks. Sources conflate them constantly. Spain is the notable exception where DNV time does count — verify per country, never generalize.
- The revised EU Blue Card Directive cut intra-EU mobility from 18 to 12 months. Pre-2024 sources still say 18.
- "Blue Card available" ≠ "Blue Card obtainable at your salary." Record the threshold, not just availability.
- A DNV is for remote work for a *foreign* employer. It does not grant local labour-market access, which changes what `job_market` means for that country.
