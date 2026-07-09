# Dual / multiple citizenship allowed

**Key:** `dual_citizenship_allowed`
**Section:** `## Dual / multiple citizenship allowed`
**Value shape:** `<Yes | No — must renounce for [nationality]><, + the exemption rule and whether [nationality] falls under it>.` (nationality from [input/background.md](../input/background.md))

## Normalization

- The question is **specifically whether a national of the user's nationality** (per [input/background.md](../input/background.md)) **must renounce** — not whether the country "allows dual citizenship" in the abstract.
- Nearly every restricting country has an exemption list (EU/EEA nationals, Ibero-American states, reciprocity treaties, refugees, spouses). State the list *and* state explicitly whether the user's nationality is on it. It usually is not.
- Renunciation required at naturalization is what matters. Whether the country later tolerates a re-acquired second passport is a different, out-of-scope question.

## Preferred sources

1. Ministry of foreign affairs / interior citizenship pages (e.g. `bmeia.gv.at` for Austria).
2. The country's nationality law text or a legal summary of it.
3. `en.wikipedia.org/wiki/<Country>_nationality_law` — acceptable as a second source, never the first.

## Search strategy

- `<country> dual citizenship renounce naturalization exemption`
- `<country> nationality law dual citizenship third-country nationals`
- Then check the exemption list against the user's nationality by name.

## Pitfalls

- **"Country X allows dual citizenship" is almost always about EU citizens.** An applicant from a non-exempt third country frequently hits renunciation where an EU/EEA national would not. This is the single most-mis-stated fact in the archive.
- Renouncing the prior citizenship is a real, slow, and in practice sometimes-refused administrative process. If a country requires it, say so plainly in the Value; the practical difficulty belongs in `notes_for_particular_nationality`.
- Some countries require *proof of release* from the prior nationality, not merely a renunciation application — a strictly harder bar. Distinguish them.
