# Childcare & international schools

**Key:** `childcare_cost_availability`
**Section:** `## Childcare & international schools`
**Value shape:** `Childcare €<N>/mo <full-time, age 3, capital>; availability <waitlist reality>. International school €<N>–<N>/yr.`

## Normalization

- Two sub-values, both required: (a) **childcare** — full-time public/subsidized crèche or preschool, one child, capital city, net of the standard means-tested subsidy for the household composition in [input/background.md](../input/background.md); (b) **international school** — annual tuition range, English-medium, primary level, capital city.
- Availability is as important as cost and is frequently the binding constraint. Record waitlist length or enrolment odds where any source quantifies them.
- Net cost after subsidy, with the gross and the subsidy shown separately when the subsidy is large (Germany, the Nordics — mostly blacklisted here, but Belgium and Austria too).

## Preferred sources

1. National/municipal childcare authority fee schedules.
2. OECD Family Database — net childcare costs as % of average wage. Comparable across countries by construction.
3. Individual international schools' published fee pages, for the range.
4. Expat forums for waitlist reality — as colour, and always labelled as anecdotal.

## Search strategy

- `OECD family database net childcare costs`
- `<capital> crèche kindergarten monthly fee 2026 subsidy`
- `international school <capital> tuition fees primary 2026`
- `<capital> daycare waiting list years`

## Pitfalls

- **All 12 existing country files say "Not researched — TODO" for this criterion.** It is the single biggest hole in the dataset. Nothing here should be inferred from the archive.
- OECD's "% of average wage" is not a euro figure and depends on a two-earner assumption that may not hold for the household in [input/background.md](../input/background.md). Many subsidies are means-tested on household income and some *require* both parents to work — check that, since it may zero out the subsidy entirely.
- International-school tuition excludes registration, capital levies, and bus fees, which can add 15–25%.
- A non-working parent at home changes whether childcare is needed at all. Record the cost anyway; the user decides.
