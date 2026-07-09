# Language requirement for citizenship

**Key:** `language_requirement_for_citizenship`
**Section:** `## Language requirement for citizenship`
**Value shape:** `<Language> <CEFR level><, + <civics/integration test name>>.` e.g. `Spanish A2 + CCSE.`

## Normalization

- Always a CEFR level (A1–C2). If a source names only a national exam, map it to CEFR and record both.
- Name the civics/integration test explicitly where one exists (CCSE, Inburgering, Einbürgerungstest, …). "Integration test required" alone is not enough.
- The requirement for *citizenship* is what's asked here. The requirement for PR is often lower — record it in `Notes` only, never in the Value.
- Note the user's baseline: English B2, no EU language, per [input/background.md](../input/background.md). This does not change the Value, but it makes the gap the relevant context.

## Preferred sources

1. National citizenship authority's language-requirement page.
2. The official exam body (Instituto Cervantes, Goethe, …).
3. Nationality-law summaries as a corroborating second source.

## Search strategy

- `<country> citizenship language requirement CEFR level`
- `<country> naturalization civics test integration exam`

## Pitfalls

- Multilingual countries: Belgium (NL/FR/DE) and Luxembourg (LU/FR/DE) let you choose, and Luxembourg's spoken-Luxembourgish requirement is the real hurdle, not the written one. Record what's actually testable.
- Some countries exempt applicants over a certain age or with local schooling — irrelevant here (age 38), don't record as the Value.
- B1 vs B2 is the most commonly mis-stated field in this whole criterion set. Get it from the authority, not a blog.
