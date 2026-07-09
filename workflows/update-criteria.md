# Workflow: update criteria from the web

For each criterion, for each in-scope country, research the current value and propose it as a change. **This workflow never writes to `output/` directly** — it produces proposals and hands them to [review-changes.md](review-changes.md).

Write proposals to `.scratch/<criterion_key>/`. Do not write to `output/` — hand off to [workflows/review-changes.md](../../workflows/review-changes.md).

## Inputs

- [input/criteria.md](../input/criteria.md) — the 16 criterion keys.
- `criteria/<key>.md` — how to research that criterion: value shape, normalization, preferred sources, search strategy, pitfalls.
- [input/background.md](../input/background.md) — household, profession, nationality. Several criteria are meaningless without it.
- [input/routes.md](../input/routes.md) — the in-scope routes.
- Current values: `output/<country>/<key>.md`.

## Scope of a run

Default to a **single criterion across all countries**, not a whole-repo refresh. One criterion at a time keeps the diff reviewable and lets you use one source pull (Numbeo, EF EPI, PISA) for every country at once, which is both cheaper and more comparable.

Accept a narrower scope on request: one criterion × one country.

## Steps

1. **Resolve scope.** Which criteria, which countries. Countries come from the current `output/` contents — if you suspect the list is stale, run [update-countries-list.md](update-countries-list.md) first.

2. **Read the criterion config.** `criteria/<key>.md`. Follow its *Normalization* section exactly — it is what makes the column comparable across countries. Read its *Pitfalls* before searching, not after.

3. **Research.** Work the config's *Search strategy*. Prefer its *Preferred sources* in the order listed. Where the config names a single cross-country table (Numbeo, EF EPI, IQAir, OECD), pull it **once** and reuse it for every country in the run — do not make 17 separate lookups that land on different snapshot dates.

4. **Record each proposed value** with:
   - the value, in the config's *Value shape*;
   - **at least two dated sources**, government/statutory preferred, with URLs;
   - any `Notes` the config calls for.

   Write proposals to `.scratch/<criterion_key>/` — never to `output/`.

5. **Hand off to review.** Run [review-changes.md](review-changes.md) with the proposals. It does the old-vs-new diff and the confirmation.

6. **After the user applies changes,** regenerate the summary via [update-results.md](update-results.md), since `output/RESULTS.md` is a view and is now stale.

## Rules

- **≥2 dated sources per fact.** A single Numbeo or Wikipedia citation is not enough. If you cannot find a second source, propose the value with `Source 2: —` and say so explicitly in the review — do not quietly ship one source.
- **Prefer current-year materials.** Policy changes yearly. A 2023 page on an expat tax regime is probably wrong.
- **No rankings, scores, or recommendations**, ever, in any field. Record values; the user compares.
- **Do not source from `archive/`.** It is historical. If a fact currently cites `archive/backup-chat.md`, that is a fact needing a real source, and this workflow is how it gets one.
- If a criterion's value is genuinely unavailable, write `Not researched — TODO` with a note on what was tried. Do not guess, and do not infer from a similar country.

## Known gaps worth targeting first

- `childcare_cost_availability` — all 12 countries say `Not researched — TODO`.
- `is_school_education_free` — every country has only one source (`Source 2: —`).
- `daily_life_english_viability` — every country's value is derived from job-market sources rather than sourced independently.
- `air_quality` and `quality_of_healthcare` — values are qualitative bands ("Moderate", "Very good") where the configs now require a number.
