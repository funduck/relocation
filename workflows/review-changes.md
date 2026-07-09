# Workflow: review changes

The shared diff-and-confirm subroutine. [update-criteria.md](update-criteria.md) and [update-countries-list.md](update-countries-list.md) both end here. It is the only workflow permitted to write facts into `output/`.

Show old → new per fact with both source sets. Apply only what the user confirms. This is the only workflow allowed to write facts into `output/`.

## Inputs

- Proposed values, from `.scratch/<criterion_key>/`.
- Current values, from `output/<country>/<criterion_key>.md`.

## Steps

1. **Diff per fact, not per file.** For each (country, criterion) pair, compare the proposed value and sources against the current ones. Classify each as:

   - **unchanged** — value and sources both still hold. Update the accessed-date only.
   - **changed** — the value moved. This is the interesting case.
   - **resourced** — value stands, but a better/fresher source was found (notably: replacing an `archive/backup-chat.md` citation with a real one).
   - **new** — the field was `Not researched — TODO`.
   - **regressed** — the new research found *less* than what's on file. Never overwrite a sourced value with a weaker one.

2. **Present the changed, resourced, and regressed ones to the user.** For each, show old value → new value, both source sets with dates, and one line on why it moved (policy change? better source? stale figure?). Group by criterion, since a single policy change often moves several countries at once.

   Summarize the unchanged ones as a count. Do not make the user read 17 rows of "no change".

3. **Flag anything that fails the repo's rules**, and say so rather than silently fixing it:
   - fewer than 2 dated sources;
   - a source older than the current year on a fast-moving criterion (`route_availability`, `effective_tax_for_individuals`, `notes_for_particular_nationality`);
   - a value that doesn't match the config's *Value shape*;
   - any comparative or evaluative phrasing that has crept in ("best", "worst", "lowest of the compared countries") — the repo does not rank.

4. **Apply only confirmed changes.** Edit the target `output/<country>/<criterion_key>.md` file and nothing else. Leave every other file byte-identical.

5. **Clean up `.scratch/`** for the applied criterion.

6. **Tell the user `output/RESULTS.md` is now stale** and point at [update-results.md](update-results.md).

## Rules

- The user confirms before anything is written. No exceptions, including for "obviously correct" changes.
- A country file is the source of truth. If a proposal disagrees with it and the proposal's sources are not clearly better, the file wins.
- Never edit a file you were not asked to update. "Update taxes for Spain" means `output/spain/effective_tax_for_individuals.md`, and nothing else.
- Preserve each fact's `Notes` unless the note is what changed.

