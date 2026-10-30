# Sources and consistency review

Reviewed on 2026-10-30 before the repository initialization commit.

## Source precedence and provenance

1. [The original Google Doc](https://docs.google.com/document/d/1hInUHMNR1seBhGFn8eq6CSvGpqxckMRFD4Qb-boT5gE/edit), titled **THE OGLE NUMBER SYSTEM**, is authoritative for the original mathematical definitions and its 17-section specification. The fetched document reports a last modification time of 2026-10-29T21:01:32.104Z.
2. The user-supplied `Ogle-Number-System-Documentation.zip` supplies the organized Markdown documentation and later author clarifications. These are identified separately where they revise or extend the original.
3. Editorial explanations and derived checks in this repository do not establish new notation rules.

[original-specification.txt](original-specification.txt) preserves the complete readable text returned by the Google Drive connector, with line endings normalized and the initial byte-order mark removed. It is a text snapshot, not a reproduction of the Google Doc's visual formatting. The live document remains authoritative for the original specification; the snapshot preserves historical wording, including the original section 9 exponentiation example.

## Comparison results

| Subject | Authoritative sections | Result |
| --- | --- | --- |
| Original Ogletron and right-associated four-base tower | 2–3 | ZIP agrees; retained unchanged. |
| Fundamental operation and stage recurrence | 3 | `F(x) = 100,000 × 10^x`, `O₀ = Ogletron`, `Oₙ₊₁ = F(Oₙ)` preserved. |
| Official stages 0–8 and terminal suffix rules | 4 | ZIP table agrees exactly. |
| Additional repetition blocks and nested counts | 5–6, 8 | Counts denote additional naming blocks; nested expressions contribute numerical values. |
| Nickname thresholds | 7 | First qualifying stage, with possible overshoot; later ZIP clarification explicitly counts fully expanded official names. |
| Arithmetic | 9 | Original arithmetic context restored; later ZIP restriction on exponentiation inside nested naming operations labeled as a revision. |
| Width, height, tower recurrence, configured sequences | 10–12 | ZIP formulas agree; width-only height-four example and configured-sequence explanation restored. |
| Recursive parameters and finite dependencies | 13–16 | Original example retained; integer-domain and termination conditions preserved. |
| Finite integers, binary representation, unbounded sequence | 14, 17 | Preserved; no assertion that expanded values can practically be stored. |

## Derived checks

These consequences check the documented naming convention without adding rules. For stage `n = 3q + r`, where `r` is 0, 1, or 2, the official name is `Ogle` followed by `q` copies of `plexian` and the ending `tron`, `plex`, or `plexian`, respectively. This reproduces stages 0–8.

Accordingly, `Ogleplexian+N(ENDING)` has stage `3(N+1)+r`, since the starting name already contains one `plexian` and the final ending is appended afterward. For example, `Ogleplexian+0(tron)` is stage 3, and `Ogleplexian+371(tron)` is stage 1116. Ending in `plexian` contributes an additional final block as well.

Expanded official-name letter lengths are `8+7q` for `tron` or `plex` endings, and `11+7q` for a `plexian` ending. Equal lengths can occur at adjacent stages, so the nickname rule must select the **first** qualifying stage rather than assuming a unique name length.

Checked the width/base table using `2^W`, tower heights one through three using small bases, original and custom symbolic towers, stages 0–8, compressed-name expansion at manageable counts, local Markdown links, and parentheses in the examples. These are documentation consistency checks, not a parser or evaluation of the enormous integers.

## Unresolved syntax retained explicitly

- **Resolved by author correction (2026-10-30):** The ZIP’s Quaogle stress test contained an extra closing parenthesis immediately before `-8B-4T`. The author confirmed it was a leftover and supplied the corrected string. Both displayed copies now use that exact correction and have balanced parentheses; the example remains experimental for the other grammar questions below.
- The original permits further nickname recursion, but the specific `Quaogle` labels come from the later ZIP experiment.
- The ZIP clarifies that `479371` in that stress test means additional naming repetitions, not ordinary numerical addition. This intended meaning does not settle the full string's grammar.
- A formal grammar, naming-extension versus arithmetic `+` precedence, case sensitivity, configuration suffix scope, and the exact mapping of compressed nickname references to official stages remain unspecified in full.
- Configured nickname expressions appear in the original sections 13 and 16, but a complete rule for configuration scope and threshold recomputation is not explicitly formalized. The examples are preserved without inventing that rule.
- The later exponentiation restriction does not redefine the fundamental exponential construction. Its full boundary for nested parameter arithmetic remains open.

No parser, license grant, or claim of a finalized formal grammar is introduced by this initialization.
