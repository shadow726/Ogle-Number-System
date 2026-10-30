# Syntax rules and current clarifications

## Original documented rules

1. Every valid Ogle-number is a finite positive integer.
2. `F(x) = 100,000 × 10^x` is the fundamental operation.
3. The default configuration is `8B-4T`.
4. The tower base is `2^W`, the height is `H`, and exponentiation is right-associative.
5. Each successive official name applies `F` once more.
6. `tron` and `plex` are terminal suffixes; `plexian` can repeat.
7. `+N(ENDING)` in compressed naming denotes naming repetitions, **not** addition to the completed number.
8. Repetition counts may themselves be values of nested Ogle expressions.
9. Nickname thresholds count letters in **fully expanded official names**.
10. Bit widths and tower heights may be nested Ogle expressions.
11. Widths and heights must be positive integers; repetition counts nonnegative integers.
12. Nested dependencies must terminate and cannot be circular.

## Later author revision: exponentiation

### Original arithmetic context

Section 9 of the original specification permits ordinary integer arithmetic in parameter and repetition-count expressions: addition, subtraction, multiplication, integer exponentiation, and other explicitly defined integer-valued operations. Normal mathematical order of operations applies, with parentheses overriding precedence. Counts must remain nonnegative integers; widths and heights must remain positive integers. Arithmetic determines parameters and does not replace `F`.

### Later restriction documented in the ZIP

The original specification allowed integer arithmetic, including exponentiation, inside parameter and repetition-count expressions. The author subsequently decided to **disallow exponentiation within nested naming operations**, to avoid ambiguity.

Exponentiation of a **completed** Ogle expression remains allowed, for example:

```text
(Ogleplexian+2618371(tron))^5
```

This raises the completed integer to the fifth power; it does not append five naming blocks.

This later restriction concerns exponentiation written inside nested naming operations. It does not remove the exponentiation used by the defining formulas `F`, `TOWER`, or `2^W`. The section 9 example containing `Duogleplexian^256` is retained only in the historical source snapshot, not endorsed as current nested syntax. The ZIP does not fully define the restriction's boundary for every nested width/height expression; that scope remains open.

## Open specification questions

- A formal grammar and complete operator-precedence table have not been published.
- The distinction between arithmetic `+` and naming-extension `+` needs explicit parsing rules.
- Deeply nested bit-width and tower-height suffix scope requires formal grouping rules.
- Quaogle and subsequent nickname tier labels are extrapolations pending formal definition.

These are documentation notes for a developing recreational notation, not claims that all edge cases are already formalized.
