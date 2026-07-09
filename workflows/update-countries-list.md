# Workflow: update countries list

Refresh the set of in-scope countries from the web, and reconcile it with what exists under `output/`. Nothing is created or deleted without the user confirming.

Present the diff and stop for confirmation before creating or deleting any file under `output/`.

## Inputs

- [input/countries.md](../input/countries.md) — the scope rule and the blacklist.
- `output/` — the country folders that exist today.

## Steps

1. **Read the scope rule.** `input/countries.md` defines scope and the blacklist.

2. **Fetch the countries** from a primary sources. For EU use (`european-union.europa.eu/principles-countries-history/eu-countries_en`).

3. **Subtract the blacklist.** Take the blacklist from `input/countries.md`. 

4. **Diff against disk.** Compare the resulting in-scope set against the country folders present under `output/`.

5. **Present the diff and stop.** Show three groups:
   - **To add** — in scope, no folder. A new country starts from `output/_template/`, copied to `output/<country>/` with every criterion marked `Not researched — TODO`.
   - **To remove** — has a folder, not in scope. Never delete without explicit confirmation; the folder may hold research worth keeping.

6. **Apply only what the user confirms.** For any country added, tell the user it needs a research pass via [update-criteria.md](update-criteria.md) — adding the file does not populate it.

## Rules

- Never write to `output/` before the user confirms.
- Never populate a new country folder with facts inferred from a neighbouring country.

## State
EMPTY
