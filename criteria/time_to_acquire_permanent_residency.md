# Time to permanent residency

**Key:** `time_to_acquire_permanent_residency`
**Section:** `## Time to permanent residency`
**Value shape:** `<N> years<, on route X>.` e.g. `5 years (Blue Card → EU Long-Term Residence).`

## Normalization

- Measure from first legal residence permit to eligibility to *apply*, not to the permit being granted.
- State which route the clock assumes. If the DNV and Blue Card clocks differ, give both.
- EU Long-Term Residence (the EU-wide 5-year status) and a national permanent-residence status are different things. Say which one the number refers to; if both exist, prefer the one reachable on an in-scope route and note the other.
- Count time already spent in Bulgaria under intra-EU Blue Card mobility where the country allows it (see `route_availability`).

## Preferred sources

1. National immigration authority's long-term/permanent residence page.
2. EU Immigration Portal — EU Long-Term Residence per country.
3. Immigration-law firms, for the interaction between route time and the PR clock.

## Search strategy

- `<country> EU long-term residence permit 5 years requirements`
- `<country> permanent residence Blue Card years counted`
- `<country> permanent residency digital nomad visa does time count`

## Pitfalls

- The EU baseline is 5 years, so 5 is the answer for most countries. Do not let that make you skip the check — physical-presence rules, absence limits, and income conditions vary and can push the effective date out.
- Absence rules matter for a remote worker: some countries void the clock after ~6 continuous months abroad.
- Do not confuse PR eligibility with citizenship eligibility. That is `time_to_apply_for_passport_citizenship`.
