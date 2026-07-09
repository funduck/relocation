# Workflow: migrate output layout (one-shot, not yet run)

Split the flat country files into the per-criterion layout the README describes. **This has not been run.** Run it once, on the user's say-so, then delete this file.

## Why

`README.md` and `AGENTS.md` describe the target:

```
output/<country>/<criterion_key>.md
```

Disk currently holds:

```
output/countries/<country>.md      # 16 ## sections each
output/countries/_template.md
```

Per-criterion files let [update-criteria.md](update-criteria.md) rewrite one fact for one country as a one-file diff, instead of a surgical edit inside a 97-line file.

## Preconditions

- All 13 files under `output/countries/` currently have **exactly** the same 16 `##` sections, in `input/criteria.md` order. Verify before starting:

  ```sh
  for f in output/countries/*.md; do diff <(grep '^## ' output/countries/_template.md) <(grep '^## ' "$f") >/dev/null || echo "MISMATCH: $f"; done
  ```

  Any mismatch must be resolved by hand first. The migration is not safe otherwise.
- Working tree is clean, so the move is reviewable as a pure restructure.

## Steps

1. **Build the section → key map** from each `criteria/<key>.md`'s `**Section:**` field. That field exists so this mapping is not guesswork. Confirm all 16 map bijectively to the 16 template headers.

2. For each country file:
   - For each `##` section, write its body to `output/<country>/<criterion_key>.md`.
   - Each new file gets an `# <Country> — <Criterion title>` heading, then the section body verbatim: `Value`, `Source 1 (date)`, `Source 2 (date)`, `Notes`.
   - Carry the source-provenance header line from the country file into each new file, or drop it into `output/<country>/README.md` once. Do not lose it.

3. Convert `output/countries/_template.md` into `output/_template/<criterion_key>.md`, one stub per criterion.

4. **Verify the migration is lossless before deleting anything:**
   - `find output -name '*.md' -not -path '*_template*' | wc -l` = countries × 16 (+ RESULTS.md).
   - Every `**Value:**` line in the old files appears in exactly one new file. Diff the sorted set of `Value` lines before and after — it must be identical.
   - No new file is empty.

5. Only then `git rm` the old `output/countries/` files, in a **separate commit** from the additions, so the move is reviewable.

6. Update the layout section of `AGENTS.md` — remove the "current vs target" split, since after this runs there is only one layout. Update `README.md` if it names `output/countries/`. Update the *Inputs* sections of the other four workflows, which currently read `output/countries/<country>.md`.

7. Delete this file.

## Rules

- **Facts do not change during a migration.** No re-sourcing, no re-wording, no fixing the `Not researched — TODO` values. Those are [update-criteria.md](update-criteria.md)'s job, in a separate pass.
- If step 4's `Value`-line diff is not empty, stop and report. Do not "fix up" the difference.
